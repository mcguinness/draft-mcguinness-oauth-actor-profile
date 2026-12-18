---
title: "OAuth Actor Profile for Delegation"
abbrev: "OAuth Actor Profile"
category: std
docname: draft-ietf-oauth-actor-profile-latest
submissiontype: IETF
number:
ipr: "trust200902"
pi:
  sortrefs: yes
area: "Security"
workgroup: "Web Authorization Protocol"
keyword:
 - oauth
 - delegation
 - actor
 - token exchange
 - token
venue:
  group: "Web Authorization Protocol"
  type: "Working Group"
  mail: "oauth@ietf.org"
  arch: "https://mailarchive.ietf.org/arch/browse/oauth/"
  github: "oauth-wg/draft-ietf-oauth-actor-profile"
  latest: "https://oauth-wg.github.io/draft-ietf-oauth-actor-profile/draft-ietf-oauth-actor-profile.html"

author:
 -
    fullname: Karl McGuinness
    organization: Independent
    email: public@karlmcguinness.com

normative:
  RFC6749:
  RFC6750:
  RFC7519:
  RFC7521:
  RFC7523:
  RFC7800:
  RFC8705:
  RFC8707:
  RFC7662:
  RFC8414:
  RFC9728:
  RFC8693:
  RFC9068:
  RFC9449:
  OpenID.Core:
    title: "OpenID Connect Core 1.0 incorporating errata set 2"
    author:
      org: OpenID Foundation
    date: 2023-12-15
    target: https://openid.net/specs/openid-connect-core-1_0.html

informative:
  JWT-GRANT-POP:
    title: "OAuth 2.0 Key-Bound JWT Authorization Grants"
    author:
     -
        fullname: Karl McGuinness
        organization: Independent
    date: 2026-12-12
    seriesinfo:
      Internet-Draft: draft-mcguinness-oauth-jwt-grant-pop-00
    target: https://www.ietf.org/archive/id/draft-mcguinness-oauth-jwt-grant-pop-00.txt
  ID-JAG:
    title: "Identity Assertion JWT Authorization Grant"
    author:
     -
        fullname: Aaron Parecki
        organization: Okta
     -
        fullname: Karl McGuinness
        organization: Independent
     -
        fullname: Brian Campbell
        organization: Ping Identity
    date: 2026-10-31
    seriesinfo:
      Internet-Draft: draft-ietf-oauth-identity-assertion-authz-grant-06
    target: https://www.ietf.org/archive/id/draft-ietf-oauth-identity-assertion-authz-grant-06.txt
  WAG:
    title: "Workload Authorization Grant"
    author:
     -
        fullname: Paul Carleton
        role: editor
     -
        fullname: Nick Steele
     -
        fullname: Aaron Parecki
     -
        fullname: Arndt Schwenkschuster
     -
        fullname: Brian Campbell
    date: 2026-11-02
    seriesinfo:
      Internet-Draft: draft-carleton-workload-authz-grant-02
    target: https://www.ietf.org/archive/id/draft-carleton-workload-authz-grant-02.txt
  RFC8725:
  RFC8792:
  I-D.ietf-oauth-identity-chaining:
  I-D.ietf-oauth-transaction-tokens:

...

--- abstract

This document profiles the OAuth 2.0 Token Exchange `act` claim for delegated access.  It requires issuer-scoped actor identifiers in JSON Web Token (JWT) assertion grants and JWT access tokens.  It specifies how authorization servers identify and authorize actors, preserve delegation chains, and bind sender-constrained tokens to the current actor's key or certificate.  These rules cover token exchange, JWT assertion grant redemption, authorization code redemption, and refresh.  The document also specifies how resource servers validate delegated requests.

--- middle

# Introduction

OAuth 2.0 Token Exchange {{RFC8693}} defines the `act` (actor) claim for delegation.  The top-level `sub` identifies the subject, the outermost `act` identifies the current actor, and nested `act` objects identify prior actors.  {{Section 1 of RFC8693}} anticipates additional profiles defining requirements for the parties and trust involved in token exchange.

A service, workload, or AI agent can call an API on behalf of a user or another workload, often across trust domains.  The resource server needs to determine whether the subject may perform the operation and whether the current actor may perform it for that subject.

Several actors can share one OAuth client registration, so `client_id` alone might not identify the actor.  Token Exchange also permits an actor object to omit `iss`, so an actor identifier alone does not establish its namespace.  {{RFC8693}} leaves open how an issuer establishes an actor, preserves the chain across token types, and binds a token to its presenter.

This document profiles the `act` claim for delegated access.  It requires both `act.iss` and `act.sub` in every actor object so that recipients can identify each actor in its namespace.  It specifies how authorization servers identify and authorize actors, preserve delegation chains, and bind sender-constrained tokens to the current actor's key or certificate.

The rules cover token exchange, JWT assertion grant redemption, authorization code redemption, and refresh.  They apply to human, service, workload, and AI agent delegation.  The profile also defines [resource server checks](#resource-server-processing), metadata ({{metadata}}), and [extension points](#extension-points) for companion profiles.

The [cross-domain example](#cross-domain-delegation-example) traces delegation from a user through an AI assistant to a booking tool.  The [service-to-service example](#service-to-service-delegation-example) illustrates resource server authorization and refresh.

## Related Work

Identity Chaining {{I-D.ietf-oauth-identity-chaining}} propagates subject identity across trust domains.  This profile supplies the actor processing left open by the Identity Assertion JWT Authorization Grant (ID-JAG) {{ID-JAG}}.  A grant identifying a workload, such as a Workload Authorization Grant {{WAG}}, needs explicit authorization for use as an [actor credential](#jwt-assertion-grant-as-actor-credential).

JWT Grant PoP {{JWT-GRANT-POP}} defines how to issue and redeem key-bound JWT authorization grants independently of delegation.  When both specifications apply, JWT Grant PoP governs the grant binding and this profile establishes whose key it is ({{Sections 4.2.1 and 6.5 of JWT-GRANT-POP}}).

# Conventions and Definitions {#conventions-and-definitions}

{::boilerplate bcp14-tagged}

This document uses OAuth terminology from {{RFC6749}} and {{RFC8693}}.  AS and RS denote authorization server and resource server.  DPoP denotes Demonstrating Proof of Possession and mTLS denotes mutual TLS.

Actor:
: A party acting for the subject.  The outermost `act` identifies the current (outermost) actor.  Nested `act` objects identify prior actors.

Subject:
: The principal whose authority the actor exercises.  The top-level `sub` identifies the subject.

Presenter:
: The party designated to present a token.  For a delegated token, this is the outermost actor.  A sender constraint lets a recipient verify possession of the presenter's key.  A bearer token does not identify its holder.  In Token Exchange, the requester can differ from the presenter of the `subject_token`.

Continuation:
: A Token Exchange that carries the chain forward and keeps the `subject_token`'s presenter without establishing a new actor ({{presenter-transitions}}).

Rebind:
: A Token Exchange that establishes a new actor as presenter, possibly with the same pair as the inbound outermost actor ({{presenter-transitions}}).

Grant Profile:
: A specification for issuing and redeeming JWT assertion grants, such as ID-JAG {{ID-JAG}}.

Examples can omit unrelated details.  Dot notation identifies nested members, such as `act.sub`.

# Applicability {#applicability}

A grant or credential profile, local policy or a [resource requirement](#protected-resource-metadata) can require this profile for delegated access.  An AS or RS can also select it by configuration before validation.

Where this profile is required or selected, the AS applies it to a request if any of the following holds.

*  Policy or the applicable profile requires delegation.
*  The request includes `actor_token` or a companion-defined credential or parameter for establishing a new actor.
*  The `subject_token` or assertion grant contains `act`, or trusted grant state records delegation.
*  On the [authorization code grant](#authorization-code-grant), an independent delegation basis establishes the client as a distinct actor for the resource owner.

This includes establishing delegation from an input without `act`.  The AS MUST NOT fall back to non-delegated issuance if a required check fails.  [Resource Server Processing](#resource-server-processing) defines the corresponding RS checks.  Other requests remain subject to the applicable specifications and local policy.

The requirements of this profile and applicable grant, credential and proof specifications are cumulative unless this document states otherwise.  The AS MUST enforce a credential's restrictions on the requester, target, proof, reuse and output across roles unless this document or the applicable grant or credential profile explicitly defines a different rule for that role.

The table lists eligible Token Exchange roles by credential.  Each use requires permission under the credential rules and AS policy.  Format alone never authorizes a role.  An AS need not support every combination.  [Extensions](#extension-points) can add credentials.

| Credential | Subject token | Actor token | Output |
|---|---|---|---|
| JWT assertion grant | Yes | Yes | Yes |
| JWT access token | Yes | Yes | Yes |
| [JWT client assertion](#jwt-client-assertion) | No | Yes | No |
| ID Token | Yes | No | No |
| Refresh token | Yes | No | No |
| Opaque access token with [introspection](#token-introspection) | No | No | Yes |
{: title="Token Exchange Roles"}

The Output column excludes any refresh token issued alongside the requested token.

# Actor Representation {#actor-representation}

## Actor Object {#actor-object}

The value of `act` is a JSON object with the following members.

~~~
act-object = {
  "sub"   : StringOrURI,
  "iss"   : StringOrURI,
  ? "act" : act-object,
  * StringOrURI => any        ; extension members
}
~~~

`sub`:
: REQUIRED.  The actor's identifier ({{Section 4.1 of RFC8693}}).

`iss`:
: REQUIRED.  For every identifier scheme, `act.iss` MUST identify the issuer or namespace that assigned or asserted `act.sub`.  It can equal the issuer of the token or of the actor credential, but implementations MUST NOT infer from `act.iss` which party issued the token or credential or added the actor.

`act`:
: OPTIONAL.  The preceding actor's object.  The same requirements apply to every nested actor object.

Issuers and recipients MUST ignore actor members that no applicable specification or local policy defines.  Extension members identify or describe the actor ({{Section 4.1 of RFC8693}}) and follow {{Section 4 of RFC7519}} for names.  If policy depends on an extension member, recipients MUST NOT treat its absence or an unrecognized value as satisfying that policy.

Per-actor confirmation members such as `act.cnf` are extension data with no proof-of-possession semantics here.  An inherited value can differ from top-level `cnf`.

{{Section 4.1 of RFC8693}} permits an actor object without `iss`.  A recipient [applying this profile](#applicability) MUST reject a token or assertion containing such an object.  It MUST NOT infer the missing namespace.

## Actor Identity {#actor-identity}

| Claim | Role |
|-------|------|
| Top-level `sub` | The subject |
| Outermost (`act.iss`, `act.sub`) | The current actor's identifier |
| Inner `act` objects | Prior actors, most recent first |
| `client_id`, `azp` | The OAuth client |
| Top-level `cnf` | The current presenter's key or certificate |
{: title="Roles of Delegation Claims"}

The pair (`act.iss`, `act.sub`) is the actor's canonical identifier and SHOULD remain stable across presenter key rotation.  If `act.sub` is a key thumbprint, rotating the key changes the actor's identifier.  Reassigning the pair can give another actor authority under delegations keyed to it.

Changing an identifier alone does not invalidate issued tokens.  Delegations and policy entries keyed to the old identifier transfer only by explicit association.

A token cannot represent delegation if the outermost actor identifies the subject.  This occurs if the actor's pair exactly equals the token's (`iss`, `sub`) or if [Identifier Reconciliation](#identifier-reconciliation) establishes that both identify the same entity.

A recipient MUST NOT infer delegation from client identity alone.  Implementations MUST NOT substitute `client_id`, `azp`, or other client identity signals for a present `act`.

## Identifier Reconciliation {#identifier-reconciliation}

An implementation compares identifiers using any validated tenant context.  Two identifiers refer to the same entity if either condition holds.

*  A configured mapping establishes their equivalence.
*  The identifiers are equal and trusted context establishes that one authority assigned both in the same namespace, where they are unique.

String similarity and shared naming patterns satisfy neither condition.  If neither condition holds, an implementation MUST treat the identifiers as distinct and MUST reject a request or token that requires a match.

## Delegation Chains {#delegation-chains}

Chains MUST use nested `act` objects ({{Section 4.1 of RFC8693}}).  Each token carries one linear chain.  Concurrent delegations use separate tokens.  The inbound chain is the input's entire `act` structure.  In a complete chain, the innermost actor is the first actor authorized for the subject.

Depth counts one hop per actor object.  Visible hops are the actors delivered after omission or [introspection filtering](#token-introspection).  A party knows of an omission if it removed a prior actor or learned of the omission from trusted information, including a recognized signal or `chain_complete: false`.

A recipient MUST NOT treat a chain as complete unless a trusted positive assertion, profile or trust agreement establishes completeness for the chain as delivered, including any filtering.  A known omission overrides a general guarantee.  Neither chain shape nor silence establishes completeness.

Implementations MUST enforce a local limit on visible hops (the depth limit), even for incomplete chains.  They MUST reject chains exceeding that limit or failing any local requirement for established completeness (a complete-chain requirement).  [Recorded refresh chains](#validating-an-inbound-chain) have separate recheck rules.

On paths configured to extend inherited chains, an issuer's depth limit MUST be at least two visible hops, so that it can add an actor to a one-hop chain.  On paths that accept nested chains, a recipient's depth limit MUST be at least two visible hops.  On other paths, the depth limit can be as low as one visible hop.

## Omitting Prior Actors {#omitting-prior-actors}

Issuers preserve the full chain by default and always preserve the recorded chain on [refresh](#refresh-token-grant).  The rules below apply to other issuance, including exchange of a refresh token.

An issuer MAY omit prior actors only under an extension that requires all relying parties, including recipients of derived tokens, to recognize the omission and downstream issuers to propagate its signal.  The extension MUST define signaling, propagation and recipient processing.  This profile defines no JWT omission signal.

An issuer MUST [validate and construct the chain](#issuing-a-delegated-token), including depth checks, before omitting actors.  For both omission and introspection filtering, the AS MUST retain `act` and the outermost actor and remove only whole inner actors.  Retained actors remain in order and [unchanged](#constructing-the-issued-chain) apart from their nested `act`.

The issuer MUST signal any new or known inbound omission under such an extension or reject the request as an [input-validation failure](#token-endpoint-errors-by-operation).

# Issuing a Delegated Token {#issuing-a-delegated-token}

For every token issued under this profile, the AS MUST perform the following steps.

1.  Validate the inputs under the applicable grant and input-type rules ({{token-exchange}}, {{jwt-assertion-grants}}, and {{authorization-code-and-refresh-token-grants}}), including any [inbound chain](#validating-an-inbound-chain).
2.  Identify any [new actor or carried chain](#identifying-the-actor).
3.  Apply the [Delegation Check](#delegation-check) and its authority limit.
4.  Construct [`act`](#constructing-the-issued-chain).
5.  Apply [presenter binding](#delegated-pop-validation) where applicable.
6.  Issue the token ({{token-contents}}).
{: spacing="compact"}

If step 2 identifies neither a new actor nor a carried chain, the AS MUST reject the request.  If the inputs are valid but the request fails a [delegation requirement](#delegation-check), the AS returns `actor_unauthorized`.

The AS MUST validate inputs before relying on their claims and MUST finish all checks before issuance.  For errors, see [Token Endpoint Errors](#token-endpoint-errors).

## Validating an Inbound Chain {#validating-an-inbound-chain}

An input carrying `act` is a carrier token.  For a `subject_token` or JWT assertion grant carrying `act`, the AS MUST reject the input as an [input-validation failure](#token-endpoint-errors-by-operation) unless it implements this document's or a companion profile's validation rules for that type.

The AS MUST validate the carrier under those rules before reading actor claims.  It MUST then reject the input as an input-validation failure if any of the following holds.

*  A visible [actor object](#actor-object) fails structural validation.
*  Local policy does not trust the carrier issuer to assert the outermost pair.
*  The outermost actor [identifies the subject](#actor-identity).
*  The chain fails the AS's [depth limit](#delegation-chains) or a complete-chain requirement that the AS applies.
{: spacing="compact"}

Validating the AS's own refresh token also validates its recorded chain.  Any complete-chain requirement still applies.  Local policy determines whether to recheck trust in the issuer that asserted the recorded outermost pair and whether to apply the current depth limit.  The AS repeats no other checks above.

A failed recheck makes the refresh token unusable ({{token-endpoint-errors-by-operation}}).  Temporary inability to recheck is a server error ({{token-endpoint-errors}}).

Nested `act` objects identify prior actors for informational purposes only ({{Section 4.1 of RFC8693}}).  The AS MAY rely on the validated carrier and issuer trust instead of validating each hop.  It MUST NOT infer independent authentication of prior actors from nested `act` objects.  Neither the AS nor the RS uses nested `act` objects for access control, including scope.  Depth and local repetition limits still apply.

## Identifying the Actor {#identifying-the-actor}

Only the sources below or those defined by a companion profile ({{extension-points}}) can establish a new actor.  Carrying a chain forward preserves the current actor.

| Grant | New actor | Carry forward |
|---|---|---|
| [Token Exchange](#presenter-transitions) | Validated [`actor_token`](#actor-tokens) | Continuation |
| [Authorization code](#authorization-code-grant) | Client established as distinct actor by an [independent delegation basis](#delegation-check) | None |
| [JWT assertion grant request](#delegation-in-the-assertion) | None | Assertion carries `act` |
| [`refresh_token` grant](#refresh-token-grant) | None | Recorded chain |
| Grant type covered by a [companion profile](#extension-points) | As specified | As specified |
{: title="Identifying the Actor by Grant"}

The AS MUST NOT infer delegation or designate the client as actor solely from differing `sub` and `client_id` or the absence of actor credentials.

The AS MUST derive a new actor's (`act.iss`, `act.sub`) as follows.

*  For a client established by JWT client assertion or delegation basis, the pair is the registering AS's issuer identifier and the client's `client_id`, subject to the namespace rules below.
*  For a JWT access token or JWT assertion grant, the pair is its `iss` and `sub`, subject to tenant scoping.
*  For a companion-defined source, the companion profile specifies the pair.

When an actor credential's issuer scopes `sub` by tenant, `act.sub` retains the credential's `sub`.  In that case, the AS uses validated tenant context to select a stable `act.iss` for the issuer's [tenant namespace](#actor-tokens), such as a tenant-specific issuer identifier that the issuer defines.

A pair derived from `client_id` MUST identify one actor across all tenants the AS serves.  For a given `client_id`, the AS uses a stable client-namespace identifier as `act.iss` in either case below.

*  Client identifiers are unique only within a tenant.  The namespace is then that tenant's.
*  Using the AS issuer identifier could collide with another entity's (`iss`, `sub`) in a token the AS issues.

When the request requires the client as actor and any [actor credential](#actor-tokens) presented is valid, the AS MUST reject the request with `actor_unauthorized` if the AS lacks a required client-namespace identifier or if the client's `client_id` is not a valid StringOrURI ({{Section 2 of RFC7519}}).

A pair derived from a client's `client_id` identifies that client under [Identifier Reconciliation](#identifier-reconciliation).

The AS MUST reject the request as an input-validation failure if the new actor's pair equals the input subject's (`iss`, `sub`) in a namespace where that pair is unique, or [reconciliation](#identifier-reconciliation) otherwise identifies the actor as that subject.

## Delegation Check {#delegation-check}

The check depends on how the actor was established.

*  For a [new actor](#identifying-the-actor), the AS MUST confirm under local policy that the actor is authorized to act for the subject.
*  For a carried chain, the AS SHOULD evaluate the preserved relationship.

The AS MUST reject the request if local policy prohibits the relationship or a required check fails to establish it.

A grant, consent record, `may_act` claim, or policy rule that authorizes delegation is an independent delegation basis.  A policy rule can cover a class of actors.

Outside Token Exchange, a client registration MAY serve as a basis only if it identifies one acting entity and the AS can derive the actor's identifier from the registration alone.  In Token Exchange, a basis can authorize a new actor only after the AS [identifies that actor independently](#identifying-the-actor).

When the AS knows that policy requires delegation for a client and operation (a delegation requirement), it MUST enforce that requirement across all grant types the policy covers.  This includes rejecting an otherwise valid JWT assertion grant without `act`.

For each target, the AS MUST limit issued authority to permissions that the grant and inputs permit and that the outermost actor may exercise for the subject.  When permission vocabularies differ, the AS MUST establish coverage using a mapping authorized by local policy.  Changing actor or key never expands authority.

An AS with authoritative knowledge of revocation SHOULD refuse to issue a token relying on the revoked delegation at any depth, including on continuation and refresh.  The AS determines reliance from trusted state, such as a recorded delegation basis, without relying on nested `act`.

## Constructing the Issued Chain {#constructing-the-issued-chain}

The AS MUST issue the inbound chain as `act` when it carries the chain forward or when the new actor's (`act.iss`, `act.sub`) pair equals the inbound outermost pair.  For every other new actor, the AS MUST add a new outermost object and nest any inbound chain inside it.  A match by mapping alone therefore adds a hop.

The actor chain records changes to the outermost actor pair.  A companion profile can record delegation events separately, even when the chain stays unchanged.

The AS MUST carry every inherited actor object and member unchanged, except as [Omitting Prior Actors](#omitting-prior-actors) permits.  Unchanged means equality of parsed JSON values, including all nested actors and extension members.  Member order and whitespace can differ.

For a new actor, the AS MUST NOT issue a token whose (`iss`, `sub`) equals the actor's pair.  The AS returns `actor_unauthorized` unless [input subject matching](#identifying-the-actor) already caused rejection.

If adding the actor would exceed the [depth limit](#delegation-chains), the AS MUST reject the request with `invalid_request` rather than truncate the chain.

If the AS cannot construct the chain for any other reason, it MUST reject the request as an [input-validation failure](#token-endpoint-errors-by-operation).  For example, after namespace translation the carried outermost actor might identify the subject of the issued token.

## Presenter Binding {#delegated-pop-validation}

In a sender-constrained delegated token, top-level `cnf` ({{RFC7800}}) identifies the outermost actor's key or certificate.  Proof of possession alone does not identify that actor.

The AS MUST establish a key or certificate as the outermost actor's before binding a delegated token to it.  The AS can establish this association only in the following cases.

*  A validated grant or input binds the key or certificate to the actor.  This includes a confirmation key or certificate in the actor's validated credential.
*  The [authenticated client](#identifier-reconciliation) is that actor and proves possession in this request.
*  On the authorization code grant, trusted authorization state identifies the client as the actor.  The code is bound to the client's key through `dpop_jkt` or a DPoP proof on a pushed authorization request ({{Sections 10 and 10.1 of RFC9449}}).  The redemption request proves possession of that key.
*  On the `refresh_token` grant, the requester provides fresh proof of possession of the [recorded key or certificate](#token-contents) for that actor.
*  A companion profile establishes the association.

The applicable grant and proof specifications govern confirmation methods, proof validation and binding selection.  The AS MUST enforce input constraints independently of output binding, subject to [authorized rebind](#presenter-transitions).  Recipients MUST NOT treat tokens with unsupported confirmation methods as bearer tokens.

Requesting output binding does not by itself select a binding.  A DPoP proof ({{RFC9449}}) requests access token binding.  On rebind, proof of the input binding also requests access token binding if the AS establishes the key as the new actor's.  If it does not, the proof serves only to validate the input.

Certificate binding follows {{RFC8705}}.  Registration for certificate-bound access tokens ({{Section 3.4 of RFC8705}}) or with `dpop_bound_access_tokens` ({{Section 5.2 of RFC9449}}) does not by itself require output binding.

The AS MUST reject a request if it cannot associate the selected key with the outermost actor or if no output satisfies all applicable grant, registration, policy and [presenter transition](#presenter-transitions) requirements.  It MUST NOT substitute a key or drop a selected binding to resolve a conflict.
{: #binding-by-proposed-key}

On continuation, the AS selects no new key or certificate.  The [presenter transition](#presenter-transitions) determines the output binding.  For other delegated access token issuance, the AS MUST honor a requested binding to an established actor key.

The AS MAY issue a bearer access token only if all applicable rules permit it.  This can occur when binding is optional, none is selected and no requested key is established as the actor's.  See [Assertion Binding](#assertion-binding) for the stricter rule on redemption of an unbound delegated assertion.

For an output with `token_type` of `N_A` ({{Section 2.2.1 of RFC8693}}), the AS MUST reject unbound issuance unless the output specification expressly permits it.

## Token Contents {#token-contents}

The AS MUST NOT substitute a different subject.  It MUST NOT translate `sub` into another namespace unless local policy establishes that both identifiers refer to the same subject.  The AS vouches for an actor derived from `actor_token`.  The issued token alone does not establish endorsement by the `subject_token` issuer.

The AS MUST NOT rewrite `client_id`, `azp`, or another client identifier to represent delegation.  A JWT access token's `client_id` identifies the client that requested it ({{Section 4.3 of RFC8693}}).

Issuers MUST NOT copy unrecognized top-level input claims unless designated for unchanged propagation by specification or local policy.  The signature attests only that the input contained the copied claim.  The defining specification governs origin and verification evidence.  For inherited actor members, see {{constructing-the-issued-chain}}.

Delegated JWT access tokens conform to {{RFC9068}}.  Issued JWT assertion grants MUST conform to {{RFC7523}} and their grant profile.  Both carry the [issued chain](#constructing-the-issued-chain).

When issuing a refresh token alongside a token carrying `act`, the AS MUST record with the grant the chain, known omissions and any omission signal needed on refresh.  For accompanying sender-constrained delegated access tokens, the AS MUST retain trusted state identifying the established outermost actor key or certificate.

# Token Exchange {#token-exchange}

For an [applicable](#applicability) exchange, the AS follows {{RFC8693}} and the [issuance procedure](#issuing-a-delegated-token).  The AS MUST reject the request with `invalid_request` unless it recognizes exactly one supported type for each input and permits its use as [subject token](#subject-tokens) or [actor token](#actor-tokens), as presented.

For the [permitted roles](#applicability), `subject_token_type`, `actor_token_type` and `requested_token_type` use the prefix `urn:ietf:params:oauth:token-type:` with the following suffixes.

*  `jwt` for [JWT client assertions](#jwt-client-assertion) and [JWT assertion grants](#jwt-assertion-grants), unless the grant profile specifies another type for its grants.
*  `access_token` for access tokens.
*  `id_token` for ID Tokens.
*  `refresh_token` for refresh tokens.
{: spacing="compact"}

For JWT access tokens in either role, the AS applies {{Section 4 of RFC9068}} and checks `nbf` when present ({{RFC7519}}).  It replaces the RS audience check with the [subject](#jwt-access-token) or [actor](#jwt-access-token-as-actor-credential) audience check.  It MUST NOT reject a token solely because `aud` omits the token endpoint.

Subject to [authorized rebind](#presenter-transitions), the AS MUST enforce each input's applicable authorization and proof rules, including top-level `cnf` and constraints in trusted state.  A request for output binding alone cannot satisfy an input constraint.  The AS MUST reject the exchange with `invalid_request` in either of the following cases.

*  A sender-constrained input lacks applicable authorization or proof rules.
*  The exchange requires DPoP proofs for two different keys and no implemented extension specifies how to convey and validate both.

## Subject Tokens {#subject-tokens}

The AS MUST establish the subject and any applicable chain and binding from the validated `subject_token` or its trusted grant state.  The table limits [presenter transitions](#presenter-transitions) and scope by input type.

| Subject token | Continuation | Rebind | Scope ceiling |
|---|---|---|---|
| [JWT assertion grant](#jwt-assertion-grant) | Allowed | Only if unbound | Asserted scope or, if absent, scope available at redemption |
| [JWT access token](#jwt-access-token) | Allowed | Can supersede binding | Granted scope |
| [ID Token](#id-token) | Prohibited | Allowed | Local subject authority limited by any `actor_token` scope |
| [Refresh token](#refresh-token) | Prohibited | Requires proof of any binding | Authorized grant scope unless a specification determines authority for the target |
{: title="Subject Token Rules by Type"}

For authority expressed through scope, the AS MUST apply the ceiling in the table.  It MUST reject the exchange with `invalid_scope` if no scope remains before actor restrictions or if it cannot establish [coverage](#delegation-check) for the scope it would issue.

Where an applicable specification defines another authority mechanism, its rules govern permissions expressed through that mechanism.  The [Delegation Check](#delegation-check) applies to all permissions.

### JWT Assertion Grant {#jwt-assertion-grant}

The grant profile's redemption restrictions apply to use as `subject_token`, including on rebind.

### JWT Access Token {#jwt-access-token}

If a [rebind](#presenter-transitions) supersedes a sender constraint without proof of the original binding, the AS MUST reject the request with `invalid_client` ({{Section 5.2 of RFC6749}}) if client authentication is missing or fails.  After client authentication succeeds on such a rebind, an audience qualifies for the check below only if trusted configuration establishes at least one of the following.

*  The requester is the RS named by that audience.
*  The requester is authorized to exchange this issuer's tokens for the RS named by that audience.

For every JWT access token `subject_token`, the AS MUST reject the request with `invalid_request` if the token lacks `sub` or if no `aud` value identifies an audience that local policy allows this requester to use for `subject_token` inputs from this issuer.

### ID Token {#id-token}

An ID Token establishes only the subject.  The AS validates it under {{OpenID.Core}} with the authenticated client as the Relying Party for audience validation.

The AS MUST reject the request with `invalid_client` ({{Section 5.2 of RFC6749}}) if client authentication is missing or fails.  After successful client authentication, the AS MUST reject the request with `invalid_request` if the ID Token carries `act` or if no `aud` value [identifies the client](#identifier-reconciliation).

### Refresh Token {#refresh-token}

The AS MUST NOT accept a refresh token from another issuer as `subject_token` or any refresh token as `actor_token`.

The AS MUST validate the token and recover the subject, authorized scope and any recorded chain from trusted grant state.  This state can be stored in the token if the AS protects the state's integrity.  The recorded chain is the inbound chain for [issuance](#issuing-a-delegated-token).

The AS MUST reject the request with `invalid_request` unless the AS's rules for the refresh token's client binding, sender constraint, rotation and cross-client presentation permit this use by the requester.

## Actor Tokens {#actor-tokens}

An `actor_token` MUST identify the new actor in its top-level `sub` for the types defined here or as specified by the [companion profile](#extension-points) for other types.  It does not by itself authorize delegation ({{delegation-check}}).

The AS MUST reject the request with `invalid_request` if any of the following holds.

*  The credential carries `act` or the AS does not trust its issuer for actor identity.
*  Policy requires a match to an inbound outermost actor and [reconciliation](#identifier-reconciliation) fails to establish it.
*  The issuer scopes `sub` by tenant and validated context does not identify the [tenant namespace](#identifying-the-actor) in which `sub` is unique.

Actors sharing a registration SHOULD present individual credentials.  A client assertion identifies only the shared client.

### JWT Client Assertion {#jwt-client-assertion}

A JWT `actor_token` is a client assertion if either condition holds.

*  It also serves as `client_assertion` with `client_assertion_type` of `urn:ietf:params:oauth:client-assertion-type:jwt-bearer` and `sub` equal to the authenticating client's `client_id`.
*  Both `iss` and `sub` equal the authenticated client's `client_id` ({{Section 5.2 of RFC7521}}).

A client assertion establishes the client as actor.  The AS validates it under {{RFC7523}} and MUST verify all of the following.

*  The assertion's `iss` identifies a client registered with the AS.
*  The assertion's `sub` equals that client's `client_id`.
*  The client signed the assertion with its private key and the signature verifies under its registered public key.
*  Local policy permits that client's assertion as an actor credential.
{: spacing="compact"}

For one assertion serving as both `client_assertion` and `actor_token`, the AS MAY use the client authentication already performed to derive the actor.  The checks above still apply.  The AS MUST NOT reject the `actor_token` as a replay of the `client_assertion`.

If client authentication fails, the AS MUST reject the request with `invalid_client` ({{Section 5.2 of RFC6749}}), even if the assertion also serves as `actor_token`.  If authentication succeeds but the `actor_token` fails validation or any check above, the AS MUST reject the request with `invalid_request`.

### JWT Access Token as Actor Credential {#jwt-access-token-as-actor-credential}

For a JWT access token, the AS MUST reject the request with `invalid_request` if any of the following holds.

*  No `aud` value identifies an accepted actor-credential audience.
*  The token lacks top-level `cnf` and `sub` does not [identify the authenticated client](#identifier-reconciliation).
*  For a sender-constrained token, the AS cannot establish under the credential profile or its agreement with the issuer that `sub` identifies the bound presenter.

For example, the issuer can identify the resource owner in `sub` ({{Section 2.2 of RFC9068}}) and bind the token to the client's DPoP key ({{Section 6 of RFC9449}}).  Proof of that key alone does not establish the resource owner as presenter.

For top-level `cnf`, proof of possession depends on the confirmation method.

*  For DPoP, the AS validates the proof under {{Section 4.3 of RFC9449}} and matches the proof key's thumbprint to `cnf.jkt`.
*  For mutual TLS, the AS matches the client certificate thumbprint to `cnf.x5t#S256` ({{Section 3 of RFC8705}}).

### JWT Assertion Grant as Actor Credential {#jwt-assertion-grant-as-actor-credential}

The AS MUST reject the request with `invalid_request` unless `sub` identifies the party presenting the assertion.  Naming a redeemer is insufficient.

The AS follows the grant profile's rules for establishing this association or, absent such rules, its agreement with the issuer.  If the assertion lacks top-level `cnf`, the AS can establish the association only by [matching](#identifier-reconciliation) `sub` to the authenticated client or by a method the grant profile defines.

The grant profile's [redemption and output restrictions](#applicability) apply by default.

## "may_act" (Authorized Actor) Claim {#may-act-authorized-actor-claim}

In a validated `subject_token`, `may_act` ({{Section 4.4 of RFC8693}}) MAY satisfy the [Delegation Check](#delegation-check) for an [independently established actor](#identifying-the-actor) only if both conditions hold.

*  Local policy trusts the issuer of the `subject_token` to assert `may_act` for this subject.
*  The claim's canonical identifier [matches](#identifier-reconciliation) the actor, taking into account any validated tenant context from the token.

Naming the authenticated client does not establish it as the actor.  The AS MUST NOT copy `may_act` into an issued token.

For example, if policy requires the client to become a new actor, mTLS client authentication and a matching `may_act` alone leave that requirement unmet.  The AS returns [`actor_unauthorized`](#presenter-transitions).

The canonical identifier is (`may_act.iss`, `may_act.sub`).  If `may_act.iss` is absent, the `subject_token`'s `iss` takes its place.  If both are absent, there is no canonical identifier.  For a present but invalid `may_act.iss` (not a StringOrURI), the AS MUST NOT use the claim and MUST NOT fall back to the `subject_token`'s `iss`.

## Presenter Transitions {#presenter-transitions}

A Token Exchange is delegated when it establishes a new actor or carries an inbound chain.

Even if continuation is possible, the AS MUST reject the request with `actor_unauthorized` when all three conditions hold.

*  Local policy requires the client to become a new actor.
*  Any [actor credential](#actor-tokens) that the request presents is valid.
*  No [source of a new actor](#identifying-the-actor) establishes the client as that actor.
{: spacing="compact"}

For delegated exchange, the AS MUST apply exactly one of the following transitions [permitted for the input type](#subject-tokens).  It MUST reject the request with `invalid_request` if none applies.  Continuation requires that no new actor was established.

Bound continuation:
: The `subject_token` is bound.  The AS MUST verify the requester's proof against that binding.  Bound output retains that binding.  The AS MAY remove it only if local policy and all applicable input, request and output rules permit removal.

Bearer continuation:
: The `subject_token` is unbound.  The AS MUST verify that the authenticated requester [matches](#identifier-reconciliation) its outermost actor.  The output remains unbound.

Rebind:
: The AS establishes a new actor and MUST verify the new presenter's proof for bound output ({{delegated-pop-validation}}).  All [subject token conditions](#subject-tokens) apply.  The AS can dispense with proof of the `subject_token` binding only where its type permits superseding that binding and no other applicable rule requires proof.

# JWT Assertion Grants {#jwt-assertion-grants}

On redemption, the client presents a JWT authorization grant ({{RFC7521}}) in the `assertion` parameter.  The grant type is `urn:ietf:params:oauth:grant-type:jwt-bearer` ({{Section 2.1 of RFC7523}}) or another grant type specified for that purpose.  The grant profile and client registration can restrict that choice.

## Validating the Assertion {#validating-the-assertion}

For redemption and either [Token Exchange](#token-exchange) input role, the AS MUST validate the assertion under {{Section 3 of RFC7523}} and its grant profile.  The AS MUST distinguish grants from other JWTs under the grant profile or, absent one, its agreement with the issuer ({{Section 3.12 of RFC8725}}).  Client authentication assertions follow [Actor Tokens](#actor-tokens) only when also presented as `actor_token`.

## Delegation in the Assertion {#delegation-in-the-assertion}

For an assertion carrying `act`, the AS MUST [validate the chain](#validating-an-inbound-chain).  It MUST reject the assertion as an [invalid input](#token-endpoint-errors-by-operation) if any of the following holds.

*  The AS does not trust the issuer, under local policy and its agreement with that issuer, to assert delegation from the subject to the outermost actor.
*  Trusted namespace information identifies the issuer as the outermost actor.  Equality of `iss` with `act.iss` or `act.sub` alone is insufficient.
*  The AS does not accept prior actors and finds a nested `act` or a recognized signal of their omission.

The [Delegation Check](#delegation-check) separately evaluates local authorization.

On redemption, the AS carries the chain forward.  For an unbound delegated assertion, the AS MUST reject the redemption request as an [input-validation failure](#token-endpoint-errors-by-operation) unless at least one of the following holds.

*  The authenticated client [matches](#identifier-reconciliation) the outermost actor.
*  The assertion names the authenticated client as an authorized redeemer under the grant profile.

Permission to redeem establishes neither actor identity nor the right to continue in Token Exchange.

## Assertion Binding {#assertion-binding}

The grant binding specification governs binding selection at issuance, whether an input proof also requests binding, and the bindings permitted at redemption.  For example, {{Sections 2, 3, and 4 of JWT-GRANT-POP}} cover confirmation methods, grant type selection, proofs and errors.

Where the grant type, grant profile or AS policy requires grant binding, the AS MUST reject an assertion that is unbound or lacks the required confirmation method.

For any use of a bound assertion, the AS MUST verify possession against the issuer's binding under rules applicable to that operation or reject the assertion.  An output proof alone cannot satisfy this check.

[Presenter Binding](#delegated-pop-validation) also applies.  On redemption of an unbound delegated assertion, the AS MUST honor a request for output binding or reject the request.  If the AS cannot associate the requested key with the outermost actor, it returns `invalid_request`.

## Assertion Replay {#assertion-replay}

The AS MUST enforce the use limits set by the grant rules and AS policy across redemption and use as `subject_token` or `actor_token`, including concurrent requests.  Changing roles or proving possession does not reset a limit.  Unless the grant profile specifies otherwise, only successful issuance counts as a use.

# Authorization Code and Refresh Token Grants {#authorization-code-and-refresh-token-grants}

For both grants, a DPoP proof requests a DPoP-bound access token even when it also proves the binding of the code or refresh token ({{Sections 5 and 10 of RFC9449}}).  [Presenter Binding](#delegated-pop-validation) determines whether the key belongs to the actor.

## Authorization Code Grant {#authorization-code-grant}

When an [independent delegation basis](#delegation-check) establishes that the client is a distinct actor for the resource owner, the issued token carries that client's [actor pair](#identifying-the-actor) in `act` regardless of requested scope.

A DPoP proof first presented at code redemption cannot by itself establish the actor's key, even with Proof Key for Code Exchange (PKCE).

## Refresh Token Grant {#refresh-token-grant}

On the `refresh_token` grant ({{Section 6 of RFC6749}}), the AS MUST carry the [recorded chain](#validating-an-inbound-chain) and any recorded omission signal into the refreshed token unchanged, or reject the request.  It MUST NOT omit actors.  The recorded chain persists after the token carrying it expires.

For the refreshed token, the AS checks that the outermost actor does not [identify the subject](#actor-identity) and applies the [Delegation Check](#delegation-check).  For errors, see [refresh denials](#refresh-denials).

The refresh token's client binding is independent of the delegated access token's `cnf`.

If the AS [recorded an actor key or certificate](#token-contents), it MUST verify fresh proof of possession and retain that binding on refresh unless one of the following applies.

*  The AS establishes that the authenticated client [is the recorded outermost actor](#identifier-reconciliation).  The usual [presenter binding rules](#delegated-pop-validation) apply.
*  The AS authenticates the same actor and binds the refreshed token to a replacement key or certificate under a companion profile.

If the AS cannot meet this requirement, it MUST reject the request with `invalid_request` unless a [more specific error](#proof-errors) applies.

# Resource Server Processing {#resource-server-processing}

## Validating a Delegated Request {#validating-a-delegated-request}

On a path [using this profile](#applicability), the RS treats a request as delegated if any of the following holds.

*  The JWT access token or active [introspection response](#token-introspection) contains `act`.
*  The active introspection response contains `chain_complete`.
*  Resource policy requires a distinct actor authorized to act for the subject on this path or operation.
*  The RS has trusted token-specific information that the token was issued as delegated.

Otherwise, the RS can serve a non-delegated request even if `actor_profiles_required` lists a profile.

For delegated requests, the RS MUST perform these checks.

1.  Obtain validated claims by either method.

    *  Validate the JWT access token locally under {{Section 4 of RFC9068}}, checking `nbf` when present ({{RFC7519}}).
    *  Use the active response to the RS's query at a trusted introspection endpoint ({{Sections 2.2 and 4 of RFC7662}}).

    Verify any sender constraint, including `cnf.jkt` ({{Section 7 of RFC9449}}) and `cnf.x5t#S256` ({{Section 3 of RFC8705}}).  Verify issuer trust for the claims, including the outermost (`act.iss`, `act.sub`) pair when both are valid StringOrURI values.
2.  Reject the token if it lacks `act` or any visible actor fails [Actor Object](#actor-object) validation.  Apply the RS's [depth limit and any complete-chain requirement](#delegation-chains).
3.  Reject the token if the outermost actor [identifies the subject](#actor-identity).
4.  Establish both of the following.

    *  The subject has authority for the operation.
    *  The current actor may exercise that authority for the subject.

    A delegation from the subject to the actor can establish the actor's authority.  The RS can also rely on `scope` if it trusts the issuer to grant that scope to the actor for this subject.

    When local policy expects `client_id` or `azp` to identify the actor, the actor check includes [Identifier Reconciliation](#identifier-reconciliation).

A DPoP proof alone does not establish a sender constraint for a token without a top-level `cnf`.  When the request uses the DPoP authentication scheme, the RS applies {{Section 7.1 of RFC9449}}.  A token whose `cnf` carries only confirmation methods that the RS does not support fails validation.

The RS handles failures as follows.

*  For a token that fails step 1, 2, or 3, the RS MUST reject it with HTTP 401 and `invalid_token` ({{Section 3.1 of RFC6750}}), except that a DPoP proof failure follows {{Section 7 of RFC9449}}.
*  If the token lacks a required scope or the subject lacks authority for the operation, the RS rejects the request as it would a non-delegated request.
*  If scope and subject checks pass but the completed actor check in step 4 fails (an actor denial), the RS MUST return HTTP 403 with `actor_unauthorized` in the `error` attribute of the applicable `WWW-Authenticate` challenge (Bearer, {{Section 3 of RFC6750}}, or DPoP, {{Section 7.1 of RFC9449}}).

   If local policy requires concealing which check failed, the RS MUST instead respond as it would if the subject lacked authority for that operation, without distinguishing the two denials in the status code, challenge or body.
*  Temporary inability to decide is a server error (HTTP 5xx).  The client can retry.

Outside its trust domain, the RS MUST NOT disclose actor-specific reasons beyond the error code, even in `error_description`.

## Token Introspection {#token-introspection}

{{Section 2.2 of RFC7662}} governs inactive responses.  An active introspection response for a delegated token contains the following members.

`sub`:
: REQUIRED.  The subject.

`act`:
: REQUIRED.  The [actor object](#actor-object), structured as in the JWT form.

`scope`:
: REQUIRED if the token grants scope.  The granted scope.

`iss`:
: REQUIRED when the AS has a stable issuer identifier.

`cnf`:
: REQUIRED for a sender-constrained token, as {{Section 6.2 of RFC9449}} and {{Section 3.2 of RFC8705}} specify.

`chain_complete`:
: OPTIONAL.  Whether the returned chain is complete.

The AS MUST return the issued chain but MAY [filter prior actors](#omitting-prior-actors) under local privacy policy.

The following rules govern the `chain_complete` boolean.

*  For any [known omission](#delegation-chains), including filtering, the AS MUST return `"chain_complete": false`.  If the AS knows the issued chain already omitted actors, it MUST also return any signal that the omission extension defines for introspection.
*  The AS MAY return `"chain_complete": true` only if it has established that the issued chain is complete and it returns that chain in full.
*  In all other cases, the AS MUST omit `chain_complete`.

# Token Endpoint Errors {#token-endpoint-errors}

For requests [within scope](#applicability), the AS MUST return the following errors under {{Section 5.2 of RFC6749}} unless a more specific rule applies.  Input validation includes required identity matches and chain processing, but not `may_act` matching, which affects only the [Delegation Check](#delegation-check).

Failed client authentication takes precedence over actor validation.  Input-validation failures take precedence over delegation denials.  Unless client authentication failed, a temporary inability to decide is a server error (HTTP 5xx).  For example, a revocation service might be unavailable.  The client can retry the request.

| Operation | Failure | Error |
|---|---|---|
| Any | Required client authentication missing or failed | `invalid_client` |
| Token Exchange | Invalid or unusable input, including an assertion or refresh token | `invalid_request` ({{Section 2.2.2 of RFC8693}}) |
| JWT assertion grant request | Invalid or unusable grant | `invalid_grant` ({{Section 3.1 of RFC7523}}) |
| Authorization code or refresh | Invalid, expired, revoked or unusable code or refresh token | `invalid_grant` |
| Any | Other invalid input | `invalid_request` |
| Any | Delegation denied or required delegation unmet | `actor_unauthorized` |
| Token Exchange or delegated issuance | [Scope check](#subject-tokens) fails or authority limit alone excludes all requested scope | `invalid_scope` |
| Delegated issuance | Unsupported target or unmet resource requirement | `invalid_target` |
{: #token-endpoint-errors-by-operation title="Token Endpoint Errors by Operation"}

`actor_unauthorized` is an extension error permitted by {{Section 2.2.2 of RFC8693}}.

On the `refresh_token` grant, the refresh token is unusable if the AS cannot reproduce the recorded chain or if a recheck of issuer trust or chain depth fails.  If delegation, authority, or completeness policy prevents refresh, the AS distinguishes two cases.
{: #refresh-denials}

*  If no refresh can succeed, the AS returns `invalid_grant`.
*  Otherwise, the AS returns `invalid_scope` or `invalid_target` according to the requested scope or resource.

Grant and proof specifications govern their own errors, including nonce challenges ({{Section 8 of RFC9449}}).  This profile specifies the following cases.
{: #proof-errors}

*  In Token Exchange, the AS returns `invalid_target` if it declines a requested target.  Otherwise, the AS returns `invalid_request` for an assertion that is invalid or fails its grant specification's checks ({{Section 2.2.2 of RFC8693}}).
*  On authorization code redemption or refresh, the AS returns `invalid_dpop_proof` if a required DPoP proof is missing or a valid proof uses the wrong key for a DPoP-bound code or refresh token.

If no error is specified, the AS treats a failed input proof as an input-validation failure and returns `invalid_request` for an unsatisfied output binding.

# Metadata {#metadata}

## Authorization Server Metadata {#authorization-server-metadata}

`actor_profiles_supported`:
: OPTIONAL.  JSON array of profile URIs in AS metadata ({{RFC8414}}).  The value `urn:ietf:params:oauth:actor-profile:base` indicates support for issuing delegated tokens under this profile.  It does not guarantee acceptance of a particular request.

## Protected Resource Metadata {#protected-resource-metadata}

`actor_profiles_required`:
: OPTIONAL.  JSON array of profile URIs in protected resource metadata ({{RFC9728}}).  An RS requiring this profile for delegated access SHOULD list `urn:ietf:params:oauth:actor-profile:base`.  Listed requirements apply resource-wide to delegated tokens.  Separate resource identifiers allow different requirements ({{Section 3.1 of RFC9728}}).

For delegated issuance, the AS applies all profiles required by configuration or resource metadata for each target resource, even if the metadata omits this profile.  The AS MUST reject the request with `invalid_target` ({{Section 2 of RFC8707}}) unless it establishes that the token satisfies them all.  An unrecognized required profile cannot be satisfied.  An opaque token requires a documented [introspection path](#token-introspection) that provides equivalent actor information.

# Extension Points {#extension-points}

A companion profile can adopt this profile by reference for the operations it identifies.  It inherits the requirements for [actor representation](#actor-representation), [issuance](#issuing-a-delegated-token) and [recipient processing](#resource-server-processing).  The grant-specific requirements in {{token-exchange}}, {{jwt-assertion-grants}} and {{authorization-code-and-refresh-token-grants}} apply to the operations those sections define.

For each new use, the companion profile MUST specify the following where existing specifications leave them open.

*  Recognition and validation, including issuer trust and how to distinguish credentials that share a type URI.
*  Permitted operations and credential roles.
*  Identity, including any new actor source and how to derive the actor pair.
*  Authority, including any scope ceiling.
*  Authorized presenters, requester authentication or association, and input proofs.
*  Permitted transitions, including whether rebind supersedes a binding.
*  Any additional restrictions on lifetime, reuse, issuance, or redemption.
{: spacing="compact"}

An extension that defines a property of the entire chain MUST require issuers to establish that property for the issued chain before asserting it.  For example, adding an actor can invalidate a claim that every hop has a receipt.

Independently verifiable evidence can be carried under its specification.  Once validated under that specification, it can help satisfy the [Delegation Check](#delegation-check) or the [RS checks on the subject and current actor](#validating-a-delegated-request) without replacing those checks.

Extensions MUST preserve the subject, actor pair semantics, retained actor order and top-level `cnf` association with the presenter.  They MUST NOT treat `act.iss`, nested `act` or `cnf` as independent evidence of earlier hops.

Extensions MUST specify propagation and handling of absent top-level claims and, for actor evidence, alignment with visible actors after omission or filtering and interpretation of partial coverage.

Implementations MUST ignore unknown claims, metadata and introspection members unless applicable policy or specification defines them.

An RS that implements only this profile applies {{validating-a-delegated-request}} to delegated requests.  It ignores unrecognized claims under the rules above and determines chain completeness as specified in {{delegation-chains}}.

# Security Considerations

## Forged and Untrusted Actor Claims {#forged-and-untrusted-actor-claims}

An attacker who injects or forges `act` can impersonate an actor and exercise a subject's authority.  Recipients therefore validate the token and trust its issuer before reading actor claims ({{validating-an-inbound-chain}}, {{validating-a-delegated-request}}).

Granting foreign actors local rights without explicit trust extends the reach of a compromised issuer.  For example, a resource can trust a partner AS to assert actor identifiers in the partner's namespace while reserving its own namespace for local issuers.  A valid signature authenticates a self-issued assertion but does not prove that the subject delegated authority to the signer ({{delegation-in-the-assertion}}).

## Confused Deputy and Authorization Bypass

Checking only `sub` lets an unauthorized actor exercise the subject's rights.  Retaining `act` and the outermost actor when omitting prior actors allows resource servers that implement only this profile to recognize delegation and enforce actor authorization ({{omitting-prior-actors}}).

A single [unchecked path](#validating-a-delegated-request), including introspection, can bypass actor policy.  Differences between documented and enforced paths can also mislead clients about `actor_profiles_required`.

## Subject Namespace Translation {#subject-namespace-translation}

Trusting an issuer to sign tokens does not imply trusting it to translate `sub` into another namespace.  The translation is authoritative only within that issuer's trust context.  Equivalence with an upstream identifier requires evidence such as a trust agreement or identity chaining.

## Presenter Binding Limits {#presenter-binding-limits}

A [named redeemer](#delegation-in-the-assertion) of an unbound assertion can hold a bearer token naming a different actor as presenter.

For non-delegated Token Exchange, other applicable specifications and local policy determine what proof of possession the AS requires for a sender-constrained `subject_token`.

For JWT access tokens, the [requester check](#jwt-access-token) limits rebind without the prior presenter's proof to the audience RS or a client authorized by trusted configuration to exchange for that RS.  Either could rebind a leaked token to an authorized actor.  The check cannot establish the prior presenter's consent.

[Refresh](#refresh-token-grant) can yield a bearer access token when [binding is optional](#delegated-pop-validation) and either the authenticated client is the recorded actor or the AS recorded no actor binding.  Without a recorded actor key or certificate, authentication as a shared client cannot establish which actor is refreshing the token.

Proof of possession does not establish exclusive use of the bound key.  Any token holder with access to the private key or an unrestricted signer can satisfy the sender constraint.  A deployment can assign each actor a separate key, as in [Workers That Share a Client Registration](#workers-that-share-a-client-registration), or restrict the signer to the actor named in the token.

## Delegation Revocation {#delegation-revocation}

Token Exchange does not generally propagate revocation ({{Section 2.1 of RFC8693}}).  A derived token or refresh grant can outlive an upstream delegation.  See [Delegation Check](#delegation-check) for the recommendation on revoked delegations.

# Privacy Considerations {#privacy-considerations}

A delegation chain can reveal user behavior, enterprise topology, software suppliers, and internal tool composition.  A stable actor pair can let recipients correlate activity across audiences.

Issuers control disclosure through audience selection.  When creating an actor object, issuers SHOULD include only the optional information the token's recipients need.  Issuers carry inherited actor objects unchanged unless [omission](#omitting-prior-actors) is permitted.  During [introspection](#token-introspection), the AS can filter inner actors for a particular recipient.

# IANA Considerations

## OAuth URI Registration {#oauth-uri-registration}

IANA is requested to register the following value in the "OAuth URI" registry:

*  URN: `urn:ietf:params:oauth:actor-profile:base`
*  Common Name: Delegated token conformance to the OAuth Actor Profile
*  Change Controller: IETF
*  Reference: [Metadata](#metadata) of this document
{: spacing="compact"}

## OAuth Authorization Server Metadata Registry

IANA is requested to register the following value in the "OAuth Authorization Server Metadata" registry ({{RFC8414}}):

*  Metadata Name: `actor_profiles_supported`
*  Metadata Description: JSON array of URIs identifying profiles the AS supports for delegated token issuance
*  Change Controller: IETF
*  Reference: [Authorization Server Metadata](#authorization-server-metadata) of this document
{: spacing="compact"}

## OAuth Protected Resource Metadata Registry

IANA is requested to register the following value in the "OAuth Protected Resource Metadata" registry ({{RFC9728}}):

*  Metadata Name: `actor_profiles_required`
*  Metadata Description: JSON array of URIs identifying profiles required for delegated access to the resource
*  Change Controller: IETF
*  Reference: [Protected Resource Metadata](#protected-resource-metadata) of this document
{: spacing="compact"}

## OAuth Extensions Error Registry {#oauth-extensions-error-registry}

IANA is requested to register the following value in the "OAuth Extensions Error Registry" ({{Section 11.4 of RFC6749}}):

*  Error Name: `actor_unauthorized`
*  Error Usage Location: token error response, resource access error response
*  Related Protocol Extension: OAuth Actor Profile for Delegation
*  Change Controller: IETF
*  Reference: [Token Endpoint Errors](#token-endpoint-errors) and [Validating a Delegated Request](#validating-a-delegated-request) of this document
{: spacing="compact"}

## OAuth Token Introspection Response Registry

IANA is requested to register the following value in the "OAuth Token Introspection Response" registry ({{Section 3.1 of RFC7662}}):

*  Name: `chain_complete`
*  Description: Boolean indicating whether the `act` chain in the introspection response is complete
*  Change Controller: IETF
*  Reference: [Token Introspection](#token-introspection) of this document
{: spacing="compact"}

--- back

# Cross-Domain Delegation Example {#cross-domain-delegation-example}

Alice authorizes a travel assistant to book a trip.  Her enterprise AS issues an ID-JAG naming the assistant as actor.  The assistant redeems it at the travel provider AS to call the booking tool.  The tool exchanges the resulting access token for one addressed to the inventory service.  In the inventory token, Alice remains the subject, the booking tool is the current actor, and the assistant is a prior actor.

| Party | Identifier |
|-------|------------|
| Alice | `https://idp.enterprise.example/users/alice` |
| Enterprise AS | `https://as.enterprise.example` |
| Travel assistant | `https://agents.enterprise.example/travel-assistant` |
| Travel provider AS | `https://as.travel-provider.example` |
| Booking tool (client) | `booking-tool` |
| Inventory service | `https://inventory.travel-provider.example` |
{: title="Parties in the Cross-Domain Example"}

The examples omit unrelated members such as `exp` and `iat`.  Request parameters appear one per line without URL encoding.  Long lines wrap as specified in {{RFC8792}}.  AgentJKT identifies the assistant's key and ToolJKT identifies the booking tool's key.  The `cnf.jkt` values are abbreviated thumbprints.

## ID-JAG from the Enterprise AS {#id-jag-from-the-enterprise-as}

The assistant presents Alice's ID Token as `subject_token`, uses one [JWT client assertion](#jwt-client-assertion) for both `client_assertion` and `actor_token`, and sends a DPoP proof for AgentJKT.

~~~
NOTE: '\' line wrapping per RFC 8792

POST /token HTTP/1.1
Host: as.enterprise.example
Content-Type: application/x-www-form-urlencoded
DPoP: <proof for AgentJKT>

grant_type=urn:ietf:params:oauth:grant-type:token-exchange
&subject_token=<Alice's ID Token>
&subject_token_type=urn:ietf:params:oauth:token-type:id_token
&actor_token=<assistant's client assertion>
&actor_token_type=urn:ietf:params:oauth:token-type:jwt
&client_assertion=<assistant's client assertion>
&client_assertion_type=urn:ietf:params:oauth:\
  client-assertion-type:jwt-bearer
&requested_token_type=urn:ietf:params:oauth:token-type:id-jag
&audience=https://as.travel-provider.example
&resource=https://api.travel-provider.example
&scope=booking:create
~~~

The enterprise AS issues an ID-JAG bound to AgentJKT.

~~~json
{
  "iss": "https://as.enterprise.example",
  "sub": "https://idp.enterprise.example/users/alice",
  "aud": "https://as.travel-provider.example",
  "resource": "https://api.travel-provider.example",
  "client_id": "travel-assistant-client-id",
  "jti": "a1b2c3d4-...",
  "scope": "booking:create",
  "cnf": { "jkt": "NzbLsXh8uDCcd7MN..." },
  "act": {
    "sub": "https://agents.enterprise.example/travel-assistant",
    "iss": "https://as.enterprise.example"
  }
}
~~~

As ID-JAG requires, `client_id` identifies the assistant's registration at the travel provider.  The [actor pair](#identifying-the-actor) identifies the assistant by its enterprise registration.  Here `act.iss` identifies the enterprise AS and `act.sub` carries the enterprise client identifier from the assertion's `sub`.

## Access Token for the Booking Tool {#access-token-for-the-booking-tool}

For a DPoP-bound ID-JAG, {{Section 4.4 of ID-JAG}} requires `jwt-dpop`.  The assistant authenticates at the travel provider and presents a fresh DPoP proof for AgentJKT.

~~~
NOTE: '\' line wrapping per RFC 8792

POST /token HTTP/1.1
Host: as.travel-provider.example
Content-Type: application/x-www-form-urlencoded
DPoP: <proof for AgentJKT>

grant_type=urn:ietf:params:oauth:grant-type:jwt-dpop
&assertion=<ID-JAG>
&client_assertion=<assistant's client assertion for this AS>
&client_assertion_type=urn:ietf:params:oauth:\
  client-assertion-type:jwt-bearer
~~~

The travel provider AS [preserves the chain](#jwt-assertion-grants) and binds the access token to AgentJKT.

~~~json
{
  "iss": "https://as.travel-provider.example",
  "sub": "https://idp.enterprise.example/users/alice",
  "aud": "https://api.travel-provider.example",
  "client_id": "travel-assistant-client-id",
  "jti": "xyz987",
  "scope": "booking:create",
  "cnf": { "jkt": "NzbLsXh8uDCcd7MN..." },
  "act": {
    "sub": "https://agents.enterprise.example/travel-assistant",
    "iss": "https://as.enterprise.example"
  }
}
~~~

The assistant calls the booking tool's API with this token and a DPoP proof for AgentJKT.

If the ID-JAG is unbound, the travel provider AS authenticates the assistant and checks the grant's `client_id` to establish the assistant's right to redeem the grant.  The AS still validates the delegation and preserves `act`.  Naming the assistant as redeemer alone would not establish an actor key.

## Access Token for the Inventory Service {#access-token-for-the-inventory-service}

The booking tool exchanges the assistant's access token at the travel provider AS.  The token names the tool's API as its audience and is bound to AgentJKT.  The tool uses its own client assertion as both `client_assertion` and `actor_token` and sends a DPoP proof for ToolJKT.

~~~
NOTE: '\' line wrapping per RFC 8792

POST /token HTTP/1.1
Host: as.travel-provider.example
Content-Type: application/x-www-form-urlencoded
DPoP: <proof for ToolJKT>

grant_type=urn:ietf:params:oauth:grant-type:token-exchange
&subject_token=<access token>
&subject_token_type=urn:ietf:params:oauth:token-type:access_token
&actor_token=<booking tool's client assertion>
&actor_token_type=urn:ietf:params:oauth:token-type:jwt
&client_assertion=<booking tool's client assertion>
&client_assertion_type=urn:ietf:params:oauth:\
  client-assertion-type:jwt-bearer
&requested_token_type=urn:ietf:params:oauth:token-type:access_token
&resource=https://inventory.travel-provider.example
&scope=inventory:check
~~~

The AS authenticates the tool and uses trusted configuration to identify the tool as the RS named by `aud`.  This permits [exchange without proof of AgentJKT](#jwt-access-token).  The exchange alone does not establish the assistant's consent to the handoff.

For this [rebind](#presenter-transitions), the AS confirms that the booking tool may act for Alice and adds it as the outermost actor.  The tool's client authentication and DPoP proof establish ToolJKT as its key.  The AS [binds the new token](#delegated-pop-validation) to ToolJKT.

The input scope `booking:create` sets the [scope ceiling](#subject-tokens).  The AS maps it to `inventory:check` because policy permits an inventory check as part of a booking.

~~~json
{
  "iss": "https://as.travel-provider.example",
  "sub": "https://idp.enterprise.example/users/alice",
  "aud": "https://inventory.travel-provider.example",
  "client_id": "booking-tool",
  "jti": "inv456",
  "scope": "inventory:check",
  "cnf": { "jkt": "0ZcOCORZNYy9ZhHiZN..." },
  "act": {
    "sub": "booking-tool",
    "iss": "https://as.travel-provider.example",
    "act": {
      "sub": "https://agents.enterprise.example/travel-assistant",
      "iss": "https://as.enterprise.example"
    }
  }
}
~~~

In the booking tool's [actor pair](#identifying-the-actor), `act.iss` identifies the travel provider AS and `act.sub` is the tool's `client_id`.  The inventory service authorizes Alice and the booking tool.  The nested `act` object identifies the assistant as a [prior actor](#validating-an-inbound-chain) for informational purposes only.

Suppose the enterprise AS guarantees that the assistant was the first actor and the travel provider AS guarantees it preserved the full chain.  If the inventory service trusts both guarantees for this token, it can treat the chain as [complete](#delegation-chains).

Without such evidence, the two visible actors leave earlier history unknown.  A service requiring complete history then rejects the token with `invalid_token`.

# Service-to-Service Delegation Example {#service-to-service-delegation-example}

A report worker acts for a billing job.  Both are workloads.  The Reports API authorizes them as a pair.

| Party | Identifier |
|-------|------------|
| Billing job (subject) | `https://workloads.example.com/billing-job` |
| Report worker (actor) | `https://workloads.example.com/report-worker` |
| AS | `https://as.example.com` |
| Reports API | `https://reports.example.com` |
{: title="Parties in the Service-to-Service Example"}

The billing job gives the report worker a bearer access token for the Reports API.  The AS permits the worker to exchange tokens for that audience.

The worker presents the bearer token as `subject_token`, uses one [JWT client assertion](#jwt-client-assertion) for both `client_assertion` and `actor_token`, and sends a DPoP proof for its key, WorkerJKT.  The AS authorizes the worker to act for the billing job and binds the new token to WorkerJKT.

~~~json
{
  "iss": "https://as.example.com",
  "sub": "https://workloads.example.com/billing-job",
  "aud": "https://reports.example.com",
  "client_id": "https://workloads.example.com/report-worker",
  "jti": "k7m2p9",
  "scope": "reports:generate",
  "cnf": { "jkt": "q3Vb8NrT0xLw5kYh2PcZ..." },
  "act": {
    "sub": "https://workloads.example.com/report-worker",
    "iss": "https://as.example.com"
  }
}
~~~

The Reports API validates the token and the DPoP proof for WorkerJKT.  In [step 4](#validating-a-delegated-request), it verifies that the billing job holds `reports:generate` and that local policy lets the worker exercise that permission for the billing job.

Suppose the worker may act only for the billing job.  If it presents an otherwise valid token for another job with `reports:generate`, the subject check succeeds but the actor check fails.  The Reports API returns HTTP 403 with `actor_unauthorized`.

Policy lets the worker continue after the billing job's access token expires.  The AS issues a refresh token ({{Section 2.2.1 of RFC8693}}) and [records the chain and actor key](#token-contents) with the grant.  Because the worker is a confidential client, the refresh token is bound to the client ({{Section 5 of RFC9449}}).  The access token remains bound to WorkerJKT.

To refresh, the worker authenticates with a new client assertion and presents a fresh DPoP proof for WorkerJKT.

~~~
NOTE: '\' line wrapping per RFC 8792

POST /token HTTP/1.1
Host: as.example.com
Content-Type: application/x-www-form-urlencoded
DPoP: <proof for WorkerJKT>

grant_type=refresh_token
&refresh_token=<refresh token>
&client_assertion=<report worker's client assertion>
&client_assertion_type=urn:ietf:params:oauth:\
  client-assertion-type:jwt-bearer
~~~

The AS authenticates the recorded actor and verifies the proof for WorkerJKT.  The new access token preserves `sub`, `act` and `cnf`.  Of the claims shown above, only `jti` changes, from `k7m2p9` to `q4t8v1`.  If the AS knows the recorded chain is lost, it returns `invalid_grant`.

## Workers That Share a Client Registration {#workers-that-share-a-client-registration}

Suppose two report workers authenticate as the same client, `report-service`.  Each presents a [JWT access token](#jwt-access-token-as-actor-credential) as `actor_token` and a DPoP proof for its own key.  The issuer, `https://idp.example.com`, names the worker in `sub`, addresses the token to the AS, and binds it to that worker's key.

The table shows the claims in each worker's access token and the Reports API's decision.  The Reports API permits only worker A to act for the billing job.

| Claim or outcome | Worker A | Worker B |
|---|---|---|
| `client_id` | `report-service` | `report-service` |
| `act.iss` | `https://idp.example.com` | `https://idp.example.com` |
| `act.sub` | `worker-a` | `worker-b` |
| `cnf.jkt` | WorkerAJKT | WorkerBJKT |
| Reports API | Accepts | HTTP 403, `actor_unauthorized` |
{: title="Workers Sharing a Client Registration"}

If the AS issues a refresh token for worker A, [refresh](#refresh-token-grant) requires proof of WorkerAJKT.  Even with A's refresh token, worker B cannot obtain a bearer token naming A just by authenticating as `report-service`.

Had each worker presented the shared client's assertion as `actor_token`, both tokens would carry the same (`act.iss`, `act.sub`), and the Reports API could not tell the workers apart ([Actor Tokens](#actor-tokens)).

## Workload Authorization Grant as Actor Credential {#workload-actor-example}

Where the applicable credential rules and AS policy permit a Workload Authorization Grant ({{WAG}}) as `actor_token`, the AS applies {{jwt-assertion-grant-as-actor-credential}}.  Suppose the grant profile or, absent applicable rules, the AS's agreement with the issuer requires the grant to be bound to the named worker's key and specifies how the worker proves possession in the exchange.

The AS verifies the proof and derives the actor from the grant's `iss` and `sub`, independently of any OAuth client registration.  It separately checks the worker's authority to act for the billing job.  Without permission for this role or evidence tying the requester to the worker, the exchange fails.

# Open Questions for the Working Group {#open-questions-for-the-working-group}

\[\[ To be removed from the final specification \]\]

1.  Should this profile or a companion define JWT signals for complete or omitted history?  Should selective disclosure and evidence of prior hops remain separate?

2.  Should a client use `urn:ietf:params:oauth:token-type:jwt` for another issuer's JWT access token in [Token Exchange](#token-exchange)?  The draft uses `urn:ietf:params:oauth:token-type:access_token` in both roles ({{Section 3 of RFC8693}}).
3.  Do deployments need two DPoP proofs in one exchange for a client-bound refresh token and a workload-bound JWT assertion grant as `actor_token`?  Should the base support that case?
4.  Is a stable identifier for a delegation or grant needed here or in a separate specification?
5.  Which, if any, of the [metadata parameters](#metadata) are needed for interoperability?
6.  Should this profile require single use and a `jti` for unbound JWT assertion grants carrying `act`, or should the applicable grant profile determine replay requirements?
7.  Should the [authorization code grant](#authorization-code-grant) remain in the base profile?

# Acknowledgments
{:numbered="false"}

The author thanks the OAuth Working Group for the specifications on which this profile builds.

# Document History
{:numbered="false"}

\[\[ To be removed from the final specification \]\]

draft-ietf-oauth-actor-profile-01

* Limited the profile to delegated access where required or selected.  Left multi-target Token Exchange to the underlying specifications.
* Removed the Transaction Token and Transaction Token Service rules, workload credentials, `sub_profile`, `entity_profiles_supported`, and deployment and capability-signaling guidance.
* Defined one issuance procedure, required validation rules for each accepted carrier token type, and preserved credential restrictions across roles.
* Rejected actors that identify the subject and required client-based actor identifiers to be stable, unique across tenants and valid as `act.sub`.
* Limited binding to established actor keys and required binding when requested and established, subject to continuation rules.
* Preserved the recorded chain on refresh and retained sender constraints when the grant records an actor key and the AS cannot identify the client as the actor.
* Defined continuation, rebind and scope ceilings by input type.  The default ceiling for refresh token inputs is the grant's authorized scope.
* Limited new actor sources in Token Exchange to `actor_token` and companion-defined sources.  `may_act` can only authorize an independently established actor.
* Limited rebind without proof of a JWT access token's binding to its audience resource servers and clients authorized to exchange for them.
* Limited authority to what the inputs permit and the outermost actor may exercise for the subject.  Required authorized mappings across permission vocabularies.
* Allowed JWT assertion grants as `actor_token` when `sub` identifies the presenter.  Applied grant use limits across roles, counting successful issuance by default.
* Rejected self-issued delegated assertions, separated issuer trust from local authorization, and required redeemer checks for unbound delegated assertions and proof for bound ones.
* Left grant claims and reuse to grant profiles and key-bound grant processing to binding specifications.  Made ID-JAG informative and replaced the normative JWT-DPoP grant reference with an informative JWT Grant PoP reference.
* Required an extension for omitting prior actors at issuance and positive evidence for completeness.  Left total depth and prior-hop revocation coverage to policy.
* Required the RS to authorize both subject and outermost actor.  Preserved ordinary scope and subject denials, allowed concealment of actor denials, and left inactive introspection responses to {{RFC7662}}.
* Defined actor errors and narrowed error precedence to client authentication, input validation and delegation denials.  Left grant and proof errors to their specifications.
* Replaced `actor_profile_required` and `actor_profile_token_exchange` with `actor_profiles_required` and `actor_profiles_supported`.  Registered `urn:ietf:params:oauth:actor-profile:base`, removed separate grant-profile signaling and allowed equivalent introspection for opaque tokens.
* Defined shared extension rules and required a propagation rule to copy unrecognized claims.
* Reorganized and condensed the draft, revised the Introduction and examples, and added open questions for the working group.

draft-ietf-oauth-actor-profile-00

* Initial working group version, adopted from draft-mcguinness-oauth-actor-profile-02 with no technical changes.

draft-mcguinness-oauth-actor-profile-02

* Added Omitting Prior Actors: chains stay complete by default, and a profile or trust agreement can permit omitting inner actors, never the outermost actor or `act`.
* Consolidated processing: one table for the issued `act`, one presenter-transition table, Common Issuance Rules, one resource server procedure, and a four-step Token Exchange procedure.
* Cited ID-JAG -06 and, as a normative reference, the JWT-DPoP grant draft for `jwt-dpop` redemption and its errors.
* Rejected rebind of a DPoP- or mTLS-bound assertion grant and refresh tokens issued by another AS.
* Every rebind confirms the actor's authorization; one that names the current outermost actor keeps the chain unchanged.
* Made `sub_profile` optional, with policy rejection limited to the subject and outermost actor.
* Strengthened the TTS scope rule and the ban on inferring delegation from the requesting client.
* Added requester checks on JWT access token and Transaction Token `subject_token`s, `may_act` rejection when the client must become the actor, and rules binding a directly redeemed unbound grant's output only to the outermost actor's key, with no bearer fallback when binding is requested or required.
* Defined when profile conformance is required, and stated resource server actor authorization as one conditional requirement.
* Prevented bearer fallback when the recipient cannot validate the token's confirmation method, required introspection responses to carry a sender-constrained token's `cnf`, and allowed a bearer output on bound continuation only where local policy and the rules for that exchange permit it.
* Required `act` on an authorization code token issued under an independent delegation basis, and pointed `act` extension member naming to the JWT claim-name rules.
* Required an accepted `aud` on a JWT access token `actor_token`, the registering AS as `act.iss` on the `may_act` path, Identifier Reconciliation of a TTS's `req_wl` with the new actor, and top-level `cnf` for a sender-constrained Transaction Token; classified self-issued grants from trusted issuer and namespace information; applied the matching row's delegation check on direct redemption; and allowed the bearer-to-bound upgrade on any presenter rebind.
* Pinned error precedence and `invalid_target` for an unmet `actor_profile_required`; a grant's (`iss`, `jti`) is consumed only when a token is issued.
* Added companion-profile extension points for token types and sources of a new actor.
* Removed migration and token-lifetime guidance, made other operational and most privacy guidance descriptive, moved the full examples to the repository, and added concise cross-domain and service-to-service examples; the Introduction opens with the travel-booking token table.

draft-mcguinness-oauth-actor-profile-01

* Restructured and tightened the text: each rule has one home, dependencies are cited rather than restated, tables cover claim roles, token types, and error mappings, Token Exchange inputs share one processing algorithm, and Security Considerations point to the rules they rely on.  Removed the Conformance section, which restated those rules.
* Revised the Introduction to state what Token Exchange leaves open and the ID-JAG extension point this profile fills.
* Added hop and visible-hop terminology; only an introspection server filters the visible `act` chain.
* Required `client_id` in JWT access tokens, per {{RFC9068}}, and limited the JWT access token structure to JWT access token output.
* Reworked presenter transitions: bearer continuation by the authenticated outermost actor, rebind by a direct presenter credential or the `may_act` client, rejection of delegated requests that fit neither mode, a new Token Exchange actor only from an `actor_token` or the `may_act` path, issuance without `act` for requests that are not delegated, a refresh token's recorded `act` chain kept on Token Exchange and on the `refresh_token` grant, every requested audience and resource issued or `invalid_target` returned, and new-presenter proof only for sender-constrained output.
* Kept nested `act` informational for access control, per {{Section 4.1 of RFC8693}}: inner actors are prior-actor context only.
* Rebind now supersedes a sender-constrained assertion grant's binding and makes the grant single-use; grant replay protection depends on an enforced grant-level sender constraint and the (`iss`, `jti`) pair.
* Aligned error codes with {{Section 2.2.2 of RFC8693}} and {{Section 3.1 of RFC7523}}: `invalid_request` on Token Exchange, `invalid_grant` on JWT bearer grants, and `actor_unauthorized` for actor-policy denials, with explicit error precedence.
* Set an ID-JAG's `aud` to the Resource Authorization Server's issuer identifier, capped the scope issued from an assertion-grant or Transaction Token `subject_token`, required `jti` in assertion grants, and required an ID Token's `aud` to match the authenticated client.
* Aligned Transaction Token rules with {{I-D.ietf-oauth-transaction-tokens}}: `act` only for delegation, `sub` unchanged on replacement, scope within the `subject_token`'s authority, and presenter proof and rejection per the deployment profile.
* Used `may_act.iss` as the identifier context when present, and preserved inherited actor objects, their extension and confirmation members, and unrecognized `sub_profile` values unchanged.
* Resource servers validate mTLS-bound tokens, require `iss` on every visible actor object when conformance is required, identify the outermost actor by its (`act.iss`, `act.sub`) pair, treat a missing `act` in introspection as an error only when delegation is indicated, and enforce the depth limit.
* Clarified actor-token classification and validation for standalone JWT client assertions, JWT access tokens, and WIMSE workload credentials, including each type's `act.iss` and a client check for a bearer JWT access token.
* Tightened the metadata triggers and added the ID-JAG token type to `requested_token_types_supported`.
* Removed BCP 14 keywords from guidance no other party can observe, made RFC 6749, RFC 7800, OpenID Connect Core, and ID-JAG normative, corrected citations, and aligned the examples on one travel scenario.

draft-mcguinness-oauth-actor-profile-00

* Initial version.
