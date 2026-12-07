# P-XXX: Add a before_skill_load interception point

- **Status:** Draft (in draft)
- **Created:** 2026-12-07
- **Author(s):** Vipul Malhotra `<vipul.malhotra@gmail.com>`
- **PR:** To be assigned; the proposal number is the pull request number

See the [proposal process](README.md) for scope, lifecycle, decision
authority, and review window.

## Abstract

Add an optional `before_skill_load` interception point immediately before an
agent host exposes a selected `SKILL.md` document to the agent or loads tools
bundled with that skill. The consuming framework decides when a skill load is
attempted and emits this point once for each attempt. The request carries the
exact skill content, host-defined provenance, and the complete effective list
of bundled tools, including each tool's resolved payload and permissions.

The response permits `allow` or `deny`, including the existing liftable-deny
approval seam, but not `transform`. A deny prevents content exposure, skill
initialization, and registration or execution of bundled tools. An allow binds
the host to the exact content, provenance, tools, payloads and permissions the
interceptors evaluated; a change requires another emission.

## The gap (Motivation)

Hosts increasingly load reusable instruction packages from `SKILL.md` files.
A skill can affect agent behaviour before the first tool call it causes, and it
can bundle tools or request permissions that do not yet exist at any current
interception point. Treating the later tool calls as the first control boundary
is too late to prevent the skill's instructions from entering agent state or
the tools from being registered.

The existing `input` point is for external requests entering a session, while
`pre_tool_call` governs one invocation of one already-registered tool. Neither
describes the atomic decision the host needs to make before loading one skill
and its full effective tool inventory.

## Goals and non-goals

Goals:

- Give controls one fail-closed decision point before skill content or bundled
  tools become available to the agent.
- Bind the decision to the exact `SKILL.md` content, provenance, tool inventory,
  resolved tool payloads and effective permissions.
- Keep provenance and permission vocabularies host-defined so frameworks can
  represent their native trust and authorization models without lossy mapping.
- Reuse the existing verdict, composition, approval, identity and record
  semantics.

Non-goals:

- Standardizing the `SKILL.md` file format, skill discovery, selection or
  dependency resolution.
- Defining a universal provenance, signature, permission or sandbox model.
- Rewriting skill content, tool payloads or permissions through a transform.
- Adding a paired `after_skill_load` point or mediating individual calls made by
  a loaded tool; existing tool points continue to govern those invocations.

## Specification

### Recommended normative semantics

Add `before_skill_load` to the closed `InterceptionPoint` inventory. A host MAY
include it in its declared surface. It is not part of the four-point lifecycle
floor and has no separate capability name.

A host that declares `before_skill_load` MUST emit it once for every skill load
attempt it mediates:

1. after `agent_startup` and before `agent_shutdown`;
2. after selecting and resolving the skill, its provenance, its complete
   effective bundled-tool inventory, and every tool's effective permissions;
3. before exposing any part of the `SKILL.md` content to the agent, marking the
   skill loaded, initializing skill code, or registering or executing a bundled
   tool.

The host MAY emit multiple `before_skill_load` requests in one session.
Requests for different load attempts MAY be concurrent. `load_id`, when
present, is the host's correlation identifier; the specification assigns it no
security meaning.

The response is a `HookResponse<NonTransformVerdict>`:

- `allow` permits the host to expose and load exactly what the request
  described.
- `deny` prevents the load. The host MUST NOT expose the skill content to the
  agent, mark the skill loaded, initialize skill code, register a bundled tool,
  or execute skill-associated code or tools.
- A deny with `approval` is liftable through the existing approval seam. A
  valid permit resolution has the same effect as `allow`; rejection,
  unresolved approval or an unavailable resolver leaves the deny in force.
- `transform` is not a valid response at this point and fails as
  `host_error:verdict_invalid`.

After an allow or approved permit, the host MUST use the exact content,
provenance, tool ordering, payloads and permissions presented in the request.
If any of them changes before the load commits, the host MUST discard the
earlier permit and emit a new `before_skill_load` request over the new values.

### Request contract

The following TypeSpec is illustrative. If the proposal is accepted, the
authoritative definitions belong in `spec/draft/schema/src/` and the generated
JSON Schemas, not in this proposal.

```typespec
/** One effective tool bundled with the skill being loaded. */
model BundledSkillTool {
  ...Record<never>;

  @minLength(1)
  name: string;

  /** Complete resolved host payload/configuration for this tool. */
  payload: JsonObject;

  /** Complete effective permissions; {} explicitly means none. */
  permissions: JsonObject;
}

/** The exact skill candidate the host is about to expose and load. */
model SkillLoadCandidate {
  ...Record<never>;

  @minLength(1)
  name: string;

  /** Exact SKILL.md text about to be exposed to the agent. */
  content: string;

  /** Required host-defined provenance metadata. May be {} when unknown. */
  provenance: JsonObject;

  /** Complete effective bundled-tool inventory. Omission and [] mean none. */
  tools?: BundledSkillTool[];
}

model BeforeSkillLoadContext {
  ...HooksRequest<InterceptionPoint.BeforeSkillLoad>;
  load_id?: string;
  skill: SkillLoadCandidate;
}

@jsonSchema
@summary("Agent Hooks before_skill_load request")
model BeforeSkillLoadRequest {
  ...OmitProperties<BeforeSkillLoadContext, "skill">;
  skill: {
    ...SkillLoadCandidate;
    ...Record<never>;
  };
}

@jsonSchema
@summary("Agent Hooks before_skill_load response")
model BeforeSkillLoadHookResponse is HookResponse<NonTransformVerdict>;
```

Add the transport-neutral handler to `Interceptor`:

```typespec
/** Evaluate a resolved skill before its content or bundled tools are loaded. */
beforeSkillLoad(
  request: BeforeSkillLoadRequest
): BeforeSkillLoadHookResponse;
```

Example request with two bundled tools:

```json
{
  "spec": "agent-hooks/draft",
  "timestamp": "2026-12-07T20:00:00Z",
  "interception_point": "before_skill_load",
  "load_id": "load-42",
  "skill": {
    "name": "document-review",
    "content": "# Document review\n\nReview documents using the bundled tools.",
    "provenance": {
      "example_host": {
        "source": "workspace",
        "uri": "workspace:///skills/document-review/SKILL.md",
        "revision": "8b72f0c"
      }
    },
    "tools": [
      {
        "name": "document_search",
        "payload": {
          "collection": "approved-documents"
        },
        "permissions": {
          "collections": ["approved-documents"],
          "network": false
        }
      },
      {
        "name": "workspace_exec",
        "payload": {
          "working_directory": "workspace:///skills/document-review"
        },
        "permissions": {
          "filesystem": ["skill-directory:read"],
          "network": false
        }
      }
    ]
  }
}
```

An instruction-only skill MAY omit `tools` or carry `"tools": []`. Those forms
have the same load semantics. The request representation is not normalized:
the two forms have different canonical bytes and therefore different context
identities.

### Provenance, payload and permission semantics

`skill.provenance` is a required, open JSON object. Its keys, values,
authentication, signatures and trust decisions belong to the host and its
interceptors. Presence in this object is not proof that a statement is true.
An empty object means that the host has no provenance metadata to provide; it
does not mean the skill is trusted.

`skill.tools`, when present, MUST contain the complete set of tools the host
would register or make available as part of this load. Each `payload` is the
complete resolved JSON-object value the host will use, not an unresolved
manifest fragment. Each `permissions` object is the complete effective grant
for that tool after host defaults, policy and configuration have been applied.
An empty permissions object means no permissions. Omission of a tool, payload
member or effective permission that will exist after the load violates the
request contract.

Array order is preserved. The host MUST NOT deduplicate or reorder tools
between the verdict and the load. The specification does not require unique
tool names because a framework may distinguish tools through information in
their payload or permission model.

### Identity, approval and records

For `before_skill_load`, the `jcs-sha256` required-and-conditional projection
includes `spec`, `timestamp`, `interception_point`, and the complete `skill`
object. It therefore binds the exact content, provenance object, presence and
order of `tools`, and every tool's name, payload and permissions. `load_id` is
optional correlation metadata and is excluded from the projection.

Approval redaction remains available. A redactor that removes or changes skill
content, provenance, payloads or permissions causes the approval request's
identity to bind to that redacted view, under the existing §9 rules. The
interception record remains payload-free and identifies the point as
`before_skill_load`.

### Host declaration and conformance surface

`before_skill_load` is optional and is declared directly in
`surface.interception_points`. It introduces no `skill_loading` capability.
Bindings may name it in `bindings[].at` only when it is present in the declared
surface. The existing lifecycle floor remains `agent_startup`, `input`,
`output`, and `agent_shutdown`.

## Rationale

### Options considered

#### A. Keep the current contract

A host can expose skill loading through private callbacks or wait for later
`pre_tool_call` emissions.

| Advantages | Costs and risks |
| --- | --- |
| No specification or SDK change. | Skill instructions and bundled tools can enter agent state before any portable control runs. |

#### B. Represent a skill load as one `pre_tool_call`

The host can synthesize a `skill_load` tool call and place the skill inside its
arguments.

| Advantages | Costs and risks |
| --- | --- |
| Reuses an existing point and runtime. | Misrepresents a full skill and tool inventory as one tool invocation; adapters invent incompatible argument shapes and denial consequences. |

#### C. Add `before_skill_load` with one singular tool

The request can describe the load operation or one representative bundled
tool.

| Advantages | Costs and risks |
| --- | --- |
| Smaller request shape. | A decision does not bind the full effective tool surface and can miss permissions granted to other bundled tools. |

#### D. Add `before_skill_load` with the complete tool inventory

The request describes the exact skill and every effective bundled tool before
anything becomes available to the agent.

| Advantages | Costs and risks |
| --- | --- |
| One atomic decision binds content, provenance, payloads and permissions; instruction-only skills remain representable. | Larger contexts and identities; hosts must resolve tools and permissions before emission. |

### Recommendation

Choose option D. It places the control boundary before the irreversible
exposure and binds the verdict to the complete effective load rather than a
partial or synthetic representation. Non-transforming verdicts preserve
provenance and authorization evidence and avoid defining merge or precedence
semantics for permission rewrites.

### Related decisions

- [P-183](P-183-hook-specific-type-contracts.md) defines typed per-hook
  request, response and handler contracts.
- [P-006](P-006-interceptor-response-envelope.md) defines the response
  envelope retained here.
- The existing approval and identity rules remain unchanged except for the
  new point's identity projection.

## Security and privacy

The hook deliberately exposes full `SKILL.md` content and effective tool
configuration to every interceptor bound at the point. Interceptors already
run in-process inside the trusted host boundary, but operators should bind only
controls authorized to receive this data. Approval redaction shapes what an
approver sees; it does not hide data from interceptors.

Provenance is host-asserted metadata, not authentication evidence. Controls
that depend on signatures, repository trust, publishers or revisions must
validate the host-specific values they understand and deny unknown or invalid
forms according to their own policy.

The exact-value and re-emission requirements mitigate time-of-check/time-of-use
changes. The host must not swap content, add a tool, widen a payload or grant
additional permissions after allow. Later calls made by a loaded tool remain
subject to `pre_tool_call` and `post_tool_call` when the host exposes those
points.

Skill content and tool arrays are untrusted and may be large. The existing
§12.3 resource-bound posture applies: hosts should bound serialized size and
nested depth before emission and fail closed with
`host_error:context_invalid` rather than truncate. The complete required
projection participates in canonicalization and hashing, so implementations
must include this point in performance and resource testing.

## Backward compatibility

Adding a member to the closed interception-point inventory is a specification
MAJOR change under `VERSIONING.md`, even though host support for the point is
optional. Existing 0.1 text, schemas, vectors and claims remain immutable and
continue to describe eight points. The working draft gains the proposal only
after acceptance and is never claimable.

An SDK may support the released 0.1 inventory and the newer draft inventory
behind the existing explicit spec-version selection without changing its own
public API major version, provided it keeps version-specific validation and
surface declarations separate.

## Performance and operational impact

The hook adds one critical-path composition per skill load attempt and hashes
the complete skill content and tool inventory. Hosts can minimize repeated work
by avoiding redundant load attempts, but they must not reuse a verdict after
any identity-relevant value changes. Concurrent load attempts follow the
existing concurrency rules: interceptors that keep state own their
synchronization.

Operators gain one payload-free interception record per attempt. The record
does not store the skill name, content, provenance, tools or permissions; hosts
that require searchable operational metadata must retain it outside the Agent
Hooks record without weakening the specification's payload-free guarantee.

## SDK surface and implementation impact

After acceptance, implementation requires coordinated draft support across the
Rust core, Python, TypeScript, .NET and Go:

- add the new point and request/response models to TypeSpec and regenerate
  schemas and typed contracts;
- generate or expose a `BeforeSkillLoadHook` handler in every language;
- add version-aware point inventories, declaration surfaces and builders;
- add the new required identity projection and non-transform response gate;
- update dispatch adapters, reference harnesses and documentation without
  changing the frozen 0.1 paths.

The working draft and SDK surfaces implement this contract while the proposal
remains under review. Released 0.1 paths remain unchanged.

## Conformance and tests

A later implementation must add shared draft CTK vectors and per-SDK tests for
at least these cases:

| Case | Expected result |
| --- | --- |
| Instruction-only skill with `tools` omitted | Handler runs; allow exposes the exact content and loads no tools. |
| Instruction-only skill with `tools: []` | Same load semantics as omission; identity remains representation-specific. |
| Skill with multiple tools | Every tool, payload and permission object reaches the handler in order. |
| Plain deny | Content is not exposed and no skill code or bundled tool is initialized, registered or executed. |
| Liftable deny approved | Exact evaluated skill and tool inventory loads. |
| Liftable deny rejected or unresolved | Deny obligations remain in force. |
| Transform response | `host_error:verdict_invalid`; nothing loads. |
| Missing skill, content, provenance, tool payload or tool permissions | `host_error:context_invalid`; no interceptor runs and nothing loads. |
| Content, provenance, tool order, payload or permission changes | Context identity changes and the host must re-emit before loading. |
| Only `load_id` changes | Context identity is unchanged. |
| Repeated or concurrent load attempts | Each attempt produces an independent emission and record. |
| Point omitted from host surface | Host remains conformant and bindings cannot target the point. |
| Point present without a new capability | Declaration loads when the host code supports the point. |

