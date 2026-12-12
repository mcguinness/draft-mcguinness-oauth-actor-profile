---
title: "OAuth Actor Profile for Delegation"
abbrev: "OAuth Actor Profile"
category: std
docname: draft-mcguinness-oauth-actor-profile-latest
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
  github: "mcguinness/draft-mcguinness-oauth-actor-profile"
  latest: "https://mcguinness.github.io/draft-mcguinness-oauth-actor-profile/draft-mcguinness-oauth-actor-profile.html"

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
    title: "OpenID Connect Core 1.0"
    author:
      org: OpenID Foundation
    date: 2014-11-08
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

...

--- abstract

This document profiles the OAuth 2.0 Token Exchange `act` claim for delegated access.  It requires issuer-scoped actor identifiers in JSON Web Token (JWT) assertion grants and JWT access tokens.  It specifies how authorization servers identify and authorize actors, preserve delegation chains during token exchange, assertion redemption, and refresh, and bind sender-constrained tokens to the current actor's key or certificate.  It also specifies how resource servers validate delegated requests.

--- middle

# Introduction

When a service calls an API on behalf of a subject, the API decides whether the subject has authority for the operation and whether the service may exercise that authority.  One OAuth client registration can serve several actors, so `client_id` alone cannot answer the second question.

OAuth 2.0 Token Exchange {{RFC8693}} defines the `act` claim, whose outermost object identifies the current actor, and permits nested `act` objects for prior actors.  Token Exchange also permits an actor object to omit `iss`.  This profile requires both `act.iss` and `act.sub` so that recipients can identify the actor in its namespace.  The top-level `sub` identifies the subject.

Alice authorizes a travel assistant to book a trip.  Her enterprise authorization server issues an Identity Assertion JWT Authorization Grant (ID-JAG) naming the assistant as actor, and the assistant redeems the grant at the travel provider's authorization server for an access token to call the booking tool.  The booking tool exchanges that token for one addressed to the inventory service.  It uses its client assertion both to authenticate and as `actor_token`.  The travel provider's authorization server authorizes the tool to act for Alice and binds the new token to the tool's key.

| Role | Booking API token | Inventory API token |
|---|---|---|
| Subject | Alice | Alice |
| Current actor | Assistant | Booking tool |
| Prior actor | None | Assistant |
| Presenter key | Assistant's key | Booking tool's key |
{: title="Access Tokens Before and After Token Exchange"}

The following excerpt shows the subject and actor claims in the inventory access token.

~~~json
{
  "sub": "https://idp.enterprise.example/users/alice",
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
{: #delegation-chain-in-the-inventory-access-token title="Delegation Chain in the Inventory Access Token"}

The inventory service checks that Alice may check inventory and that the booking tool may do so for her.

{{RFC8693}} leaves open how an issuer establishes an actor from a credential, preserves that identity across token types, and binds the resulting token to the presenter.  Deployments also need a way to advertise support for those rules.

This document defines:

*  Issuer-scoped actor identifiers.
*  Rules for validating, extending, and preserving actor information when tokens are exchanged or reissued.
*  Presenter continuation and rebind rules for sender-constrained tokens, including upgrades from bearer tokens.
*  Resource server authorization of the subject and the outermost actor, identified by (`act.iss`, `act.sub`), and metadata for advertising profile support.
*  Extension points for companion profiles that provide additional delegation evidence.

This profile applies to human, service, workload, and AI agent delegation.  The applicable grant, credential and proof specifications continue to apply unless this document states otherwise.

[Cross-Domain Delegation Example](#cross-domain-delegation-example) gives the requests for the travel-booking flow, and [Service-to-Service Delegation Example](#service-to-service-delegation-example) gives a shorter flow with a resource server decision and a refresh.

## Related Work

Identity Chaining {{I-D.ietf-oauth-identity-chaining}} propagates subject identity across trust domains.  This profile supplies the actor processing left open by ID-JAG {{ID-JAG}}.  A grant identifying a workload, such as a Workload Authorization Grant {{WAG}}, needs explicit authorization for use as an [actor credential](#jwt-assertion-grant-as-actor-credential).

JWT Grant PoP {{JWT-GRANT-POP}} defines how to issue and redeem key-bound JWT authorization grants.  It can be used independently of delegation.  When used together, JWT Grant PoP governs the grant binding and this profile establishes whose key it is ({{Sections 4.2.1 and 6.5 of JWT-GRANT-POP}}).

# Conventions and Definitions {#conventions-and-definitions}

{::boilerplate bcp14-tagged}

This document uses the OAuth terminology defined in {{RFC6749}} and {{RFC8693}}.  AS and RS denote authorization server and resource server.  DPoP denotes Demonstrating Proof of Possession and mTLS denotes mutual TLS.

Actor:
: A party acting for the subject.  The outermost `act` identifies the current actor, also called the outermost actor.  Nested `act` objects identify prior actors.

Subject:
: The principal whose authority is exercised, identified by `sub`.

Presenter:
: The party designated to present a token: for a delegated token, the outermost actor.  A sender constraint lets a recipient verify that the presenting party holds the presenter's key; a bearer token does not identify its holder.  A Token Exchange requester can differ from the `subject_token`'s presenter.

Continuation:
: A Token Exchange that carries the chain forward and keeps the `subject_token`'s presenter without establishing a new actor ({{presenter-transitions}}).

Rebind:
: A Token Exchange that establishes a new actor as presenter, possibly with the same pair as the inbound outermost actor ({{presenter-transitions}}).

Delegated-Access Requirement:
: A resource policy under which a path or operation requires delegated access: the RS permits the request only when it establishes that a distinct actor is authorized to act for the subject.

Grant Profile:
: A specification for issuing and redeeming JWT assertion grants, such as ID-JAG {{ID-JAG}}.

Examples can omit unrelated details.  Dot notation identifies nested members, such as `act.sub`.

# Applicability {#applicability}

Conformance to this profile is required for a token or assertion on a path where the applicable grant profile or local policy requires it, and for a delegated token addressed to a resource that [requires this profile](#protected-resource-metadata).

An issuer can also elect this profile by configuration.  The issuer makes this choice before validating a request.

This profile applies to a request when conformance is required or the issuer elects it.  Otherwise the applicable grant and token specifications govern, even for inputs carrying `act` with or without `iss` ({{Section 4.1 of RFC8693}}).

For delegated issuance, the AS applies each resource's [required profiles](#protected-resource-metadata), whether or not they include this one.

The table lists eligible Token Exchange inputs and outputs.  An AS need not support every combination.  Each use also needs permission under the applicable credential rules and AS policy.  A credential's format alone never authorizes a role.  [Extensions](#extension-points) can add credentials.

| Credential | Subject token | Actor token | Output |
|---|---|---|---|
| JWT assertion grant | Yes | Yes | Yes |
| JWT access token | Yes | Yes | Yes |
| [JWT client assertion](#jwt-client-assertion) | No | Yes | No |
| ID Token | Yes | No | No |
| Refresh token | Yes | No | No |
| Opaque access token with [introspection](#token-introspection) | No | No | Yes |
{: title="Token Exchange Roles"}

An actor token cannot carry `act`.  The output column describes the requested token, excluding any accompanying refresh token.

# Actor Representation {#actor-representation}

## Actor Object {#actor-object}

A conforming actor object is the JSON object value of an `act` claim with the following members.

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
: REQUIRED.  For every identifier scheme, `act.iss` MUST identify the issuer or namespace that assigned or asserted `act.sub`.  Implementations MUST NOT interpret it as identifying the token or credential issuer or the hop that added the actor, even if these coincide.

`act`:
: OPTIONAL.  The preceding actor's object.  An actor object conforms to this profile only when every actor object nested within it also conforms.

Issuers and recipients MUST ignore unrecognized actor members unless defined by specification or local policy.  Extension members identify or describe the actor ({{Section 4.1 of RFC8693}}) and follow {{Section 4 of RFC7519}} for names.  If policy depends on an extension member, recipients MUST NOT treat its absence or an unrecognized value as satisfying that policy.

Per-actor confirmation members such as `act.cnf` are extension data with no proof-of-possession semantics here.  An inherited value can differ from top-level `cnf`.

An actor object without `iss` conforms to {{RFC8693}} but not to this profile.  Implementations MUST NOT infer semantics for its absent claims.  A recipient MUST reject a token or assertion containing such an object if [conformance is required](#applicability) or the recipient is an issuer that elects or is required to issue a conforming token.

## Actor Identity {#actor-identity}

| Claim | Role |
|-------|------|
| Top-level `sub` | The subject |
| Outermost (`act.iss`, `act.sub`) | The current actor's identifier |
| Inner `act` objects | Prior actors, most recent first |
| `client_id`, `azp` | The OAuth client |
| Top-level `cnf` | The current presenter's key or certificate |
{: title="Roles of Delegation Claims"}

The pair (`act.iss`, `act.sub`) is the actor's canonical identifier and SHOULD remain stable across presenter key rotation.  A thumbprint as `act.sub` changes on rotation.  Reassigning the pair can give another actor authority under delegations keyed to it.

Changing an identifier alone does not invalidate issued tokens.  Delegations and policy entries keyed to the old identifier transfer only by explicit association.

A token cannot represent delegation if the outermost actor identifies the subject.  This occurs if the actor's pair exactly equals the token's (`iss`, `sub`) or if [Identifier Reconciliation](#identifier-reconciliation) establishes that both identify the same entity.

A recipient MUST NOT infer delegation from client identity alone.  Implementations MUST NOT substitute `client_id`, `azp`, or other client identity signals for a present `act`.

## Identifier Reconciliation {#identifier-reconciliation}

Using any validated tenant context, two identifiers identify the same entity if configured mapping rules establish that they do, or if they are equal and trusted context establishes that the same authority assigned both in one namespace in which they are unique.  String similarity and shared naming patterns satisfy neither condition.  If neither condition holds, an implementation MUST treat the identifiers as distinct and MUST reject a request or token whose processing requires them to identify the same entity.

## Delegation Chains {#delegation-chains}

Chains MUST use nested `act` objects ({{Section 4.1 of RFC8693}}).  Depth counts hops, one per object.  The inbound chain comprises the input's entire `act` structure.  Each token carries one linear chain, with separate tokens for concurrent delegations.  In a complete chain, the innermost actor is the first actor authorized for the subject.

Visible hops are the actors delivered after omission or [introspection filtering](#token-introspection).  A party knows of an omission if it removed a prior actor or learned of the omission from trusted information, including a recognized signal or `chain_complete: false`.

A recipient MUST NOT treat a chain as complete unless a trusted positive assertion, profile or trust agreement establishes completeness for the chain as delivered, including any filtering.  A known omission overrides a general guarantee.  Neither chain shape nor silence establishes completeness.

Implementations MUST enforce a local limit on visible hops (the depth limit), even for incomplete chains.  They MUST reject chains exceeding that limit or failing any local requirement for established completeness (a complete-chain requirement).  [Recorded refresh chains](#validating-an-inbound-chain) have separate recheck rules.

An implementation that also limits total depth MUST establish that the chain, including any hidden actors, fits within that limit before accepting or issuing it.  The same errors apply as for exceeding the visible depth limit.

Depth one is the interoperable minimum.  On paths configured to extend inherited chains, issuers MUST NOT refuse to extend visible depth one to two solely because of the depth limit.  On paths accepting nested chains, recipients MUST NOT reject visible depth two on that ground alone.

## Omitting Prior Actors {#omitting-prior-actors}

Issuers preserve the entire chain by default.  The [refresh token grant](#refresh-token-grant) always preserves the recorded chain.  The following rules apply to other issuance, including exchange of a refresh token.

An issuer MAY omit prior actors only under an extension that requires all relying parties, including recipients of derived tokens, to recognize the omission and downstream issuers to propagate its signal.  The extension MUST define signaling, propagation and recipient processing.  This profile defines no JWT omission signal.

An issuer MUST [validate and construct the chain](#issuing-a-delegated-token), including depth checks, before omitting actors.  For both omission and introspection filtering, the AS MUST retain `act` and the outermost actor and remove only whole inner actors.  Retained actors remain in order and [unchanged](#constructing-the-issued-chain) apart from their nested `act`.

The issuer MUST signal any new or known inbound omission under such an extension or reject the request as an [input-validation failure](#token-endpoint-errors-by-operation).

# Issuing a Delegated Token {#issuing-a-delegated-token}

For every token issued under this profile, the AS MUST perform the following steps.

1.  Validate the inputs under the applicable grant and input-type rules.  See [Token Exchange](#token-exchange), [JWT Assertion Grants](#jwt-assertion-grants), and [Authorization Code and Refresh Token Grants](#authorization-code-and-refresh-token-grants).  Validate any [inbound chain](#validating-an-inbound-chain).
2.  Identify any [new actor or carried chain](#identifying-the-actor).
3.  Apply the [Delegation Check](#delegation-check), including the authority limit.
4.  Construct [`act`](#constructing-the-issued-chain).
5.  Apply [presenter binding](#delegated-pop-validation) where applicable.
6.  Issue the token ({{token-contents}}).

If step 2 identifies neither a new actor nor a chain, the following rules apply.

*  If [delegation is required](#delegation-check), the AS rejects the request.
*  Otherwise, the AS applies the grant rules and [non-delegated processing](#identifying-the-actor), including [Presenter Transitions](#presenter-transitions) for Token Exchange.

The AS MUST validate inputs before relying on their claims and MUST finish all checks before issuance.  For errors, see [Token Endpoint Errors](#token-endpoint-errors).

## Validating an Inbound Chain {#validating-an-inbound-chain}

An input carrying `act` is a carrier token.  For a `subject_token` or JWT assertion grant carrying `act`, the AS MUST reject the input as an [input-validation failure](#token-endpoint-errors-by-operation) unless it implements this document's or a companion profile's validation rules for that type.  Recognizing the type URI is insufficient.

The AS MUST validate the carrier token under its type's rules before reading actor claims.  It MUST then reject the input as an input-validation failure if any of the following holds.

*  A visible [actor object](#actor-object) fails structural validation.
*  Local policy does not trust the carrier issuer to assert the outermost pair.
*  The outermost actor [identifies the subject](#actor-identity).
*  The chain fails the AS's [depth limit](#delegation-chains) or a complete-chain requirement that the AS applies.

Validating a refresh token issued by the AS also validates the chain it recorded for that token.  Any complete-chain requirement still applies.  Local policy determines whether the AS rechecks trust in the issuer that asserted the recorded outermost pair and whether it rechecks the current depth limit.  The AS repeats no other checks above.

A failed recheck makes the refresh token unusable ({{token-endpoint-errors-by-operation}}).  Temporary inability to recheck is a server error ({{token-endpoint-errors}}).

Inner actor objects are prior-actor context, kept for audit and downstream use; the carrier token's signature is their only endorsement.  The AS MAY rely on the validated carrier and issuer trust instead of validating each hop.  It MUST NOT treat prior actors as independently authenticated.  They are informational only ({{Section 4.1 of RFC8693}}).  No AS or RS uses them for access control, including scope.  Structural checks, including depth and local repetition limits, still apply.

## Identifying the Actor {#identifying-the-actor}

Only the sources in the following table, and a source that a companion profile defines for any grant ({{extension-points}}), establish a new actor.  Carrying a chain forward establishes no new actor.  A rebind can establish the same actor pair again [without adding a hop](#constructing-the-issued-chain).

| Grant | New actor | Carry forward |
|---|---|---|
| [Token Exchange](#presenter-transitions) | Validated [`actor_token`](#actor-tokens) | Continuation |
| [Authorization code](#authorization-code-grant) | Client established as distinct actor by an [independent delegation basis](#delegation-check) | None |
| [JWT assertion grant request](#delegation-in-the-assertion) | None | Assertion carries `act` |
| [`refresh_token` grant](#refresh-token-grant) | None | Recorded chain |
| Grant type covered by a [companion profile](#extension-points) | As specified | As specified |
{: title="Identifying the Actor by Grant"}

If the request neither establishes a new actor nor carries a chain, the AS MUST NOT include `act`.  It MUST NOT infer delegation or designate the client as actor solely from differing `sub` and `client_id` or the absence of actor credentials.

The AS MUST derive a new actor's (`act.iss`, `act.sub`) as follows.

*  For a client established by JWT client assertion or delegation basis, the pair is the registering AS's issuer identifier and the client's `client_id`, subject to the namespace rules below.
*  For a JWT access token or JWT assertion grant, the pair is its `iss` and `sub`, subject to tenant scoping.
*  For a source that a companion profile defines, the pair is as that profile specifies.

When an actor credential's issuer scopes `sub` by tenant, `act.sub` is the credential's `sub`, and the AS uses validated tenant context to select as `act.iss` a stable identifier for that issuer's [tenant namespace](#actor-tokens), such as a tenant-specific issuer identifier that the issuer defines.

A pair derived from `client_id` MUST identify one actor across all tenants served by the AS.  The AS uses a stable client-namespace identifier as `act.iss` for every pair derived from a given `client_id` in either of the following cases.

*  Client identifiers are unique only within a tenant.  The namespace is then that tenant's.
*  Using the AS issuer identifier could collide with another entity's (`iss`, `sub`) in a token the AS issues.

When the request requires the client as actor and any [actor credential](#actor-tokens) presented is valid, the AS MUST reject the request with `actor_unauthorized` if the AS lacks a required client-namespace identifier or if the client's `client_id` is not a valid StringOrURI ({{Section 2 of RFC7519}}).

A pair derived from a client's `client_id` identifies that client under [Identifier Reconciliation](#identifier-reconciliation).

The AS MUST reject the request as an input-validation failure if the new actor's pair equals the input subject's (`iss`, `sub`) in a namespace where that pair is unique, or [reconciliation](#identifier-reconciliation) otherwise identifies the actor as that subject.

## Delegation Check {#delegation-check}

The check depends on [how the actor was established](#identifying-the-actor).

*  For a new actor, the AS MUST confirm under local policy that the actor is authorized to act for the subject.
*  For a carried chain, the AS SHOULD evaluate the preserved relationship.

The AS MUST reject the request if local policy prohibits the relationship or a required check fails to establish it.

A grant, consent record, `may_act` claim, or policy rule that authorizes delegation is an independent delegation basis.  A policy rule can cover a class of acting parties.  Outside Token Exchange, a client registration MAY serve as a basis only if it identifies one acting entity and the AS can derive the actor's identifier from the registration alone.  In Token Exchange, a basis authorizes an actor only after a source of a new actor has established that actor.

When the AS knows that policy requires delegation for a client and operation (a delegation requirement), it MUST enforce that requirement on every grant type the policy covers.  It rejects any request that fails the requirement, including an otherwise valid JWT assertion grant without `act`.

Grant and input rules set the available authority.  The AS MUST limit delegated authority to what the outermost actor is authorized to exercise for the subject.  Changing actor or key never expands authority.

An AS with authoritative knowledge of revocation SHOULD refuse to issue a token relying on the revoked delegation at any depth, including on continuation and refresh.  The AS determines reliance from trusted state, such as a recorded delegation basis, without relying on nested `act`.

For denials and scope limits, see {{token-endpoint-errors-by-operation}}.

## Constructing the Issued Chain {#constructing-the-issued-chain}

When carrying a chain forward or establishing a new actor with the exact (`act.iss`, `act.sub`) of the inbound outermost actor, the AS MUST issue the inbound chain as `act`.  For every other new actor, including a match by mapping alone, the AS MUST add a new outermost object and nest any inbound chain inside it.

The AS MUST carry every inherited actor object and member unchanged, except as [Omitting Prior Actors](#omitting-prior-actors) permits.  A chain, object or member is unchanged when its parsed JSON value equals the original's, including every nested actor object and extension member; member order and whitespace can differ.

For a new actor, the AS MUST NOT issue a token whose (`iss`, `sub`) equals the actor's pair.  The AS returns `actor_unauthorized` unless [input subject matching](#identifying-the-actor) already caused rejection.

If adding the actor would exceed the [depth limit](#delegation-chains), the AS MUST reject the request with `invalid_request` rather than truncate the chain.

For any other inability to construct the chain, the AS MUST reject the request as an [input-validation failure](#token-endpoint-errors-by-operation).  This includes a carried outermost actor identifying the issued subject, for example after namespace translation.

## Presenter Binding {#delegated-pop-validation}

In a sender-constrained delegated token, top-level `cnf` ({{RFC7800}}) identifies the outermost actor's key or certificate.  Proof of possession alone does not identify that actor.

The AS MUST establish a key or certificate as the outermost actor's before binding a delegated token to it.  The AS can establish this association only in the following cases.

*  A validated grant or input binds the key or certificate to the actor.  This includes a confirmation key or certificate in the actor's validated credential.
*  The [authenticated client](#identifier-reconciliation) is that actor and proves possession in this request.
*  On the authorization code grant, trusted authorization state identifies the client as the actor.  The code is also bound to the client's key through `dpop_jkt` or a DPoP proof on a pushed authorization request ({{Sections 10 and 10.1 of RFC9449}}), and the redemption request includes proof of possession of that key.
*  On the `refresh_token` grant, the requester provides fresh proof of possession of the [recorded key or certificate](#token-contents) for that actor.
*  A companion profile establishes the association.

The applicable grant and proof specifications govern confirmation methods, proof validation and binding selection.  The AS MUST enforce input constraints independently of output binding, subject to [authorized rebind](#presenter-transitions).  Recipients MUST NOT treat tokens with unsupported confirmation methods as bearer tokens.

The AS MUST reject a request if it cannot associate the selected key with the outermost actor or if no output satisfies all applicable grant, registration, policy and [presenter transition](#presenter-transitions) requirements.  It MUST NOT substitute a key or drop a selected binding to resolve a conflict.  A request for output binding does not by itself select a binding.  Where binding is optional, no binding is selected and no requested key is established as the outermost actor's, the AS MAY issue a bearer access token if the applicable specifications and local policy permit it.  On continuation, the AS selects no new key or certificate, and [Presenter Transitions](#presenter-transitions) determines the output binding.
{: #binding-by-proposed-key}

For delegated access tokens, the AS MUST honor a requested binding to an established actor key, except on continuation ({{presenter-transitions}}).  A DPoP proof ({{RFC9449}}) requests access token binding.  On rebind, a proof of the input binding also requests access token binding if the AS establishes the key as the new actor's, and otherwise serves only to validate the input.  Certificate binding follows {{RFC8705}}.  Registration for certificate-bound access tokens ({{Section 3.4 of RFC8705}}) or with `dpop_bound_access_tokens` ({{Section 5.2 of RFC9449}}) does not by itself require output binding.

The AS MAY issue a bearer access token only if all applicable rules permit it.  For an output with `token_type` of `N_A` ({{Section 2.2.1 of RFC8693}}), the AS MUST reject unbound issuance unless the output specification expressly permits it.

## Token Contents {#token-contents}

The AS MUST NOT substitute a different subject.  It MUST NOT translate `sub` into another namespace unless local policy establishes that both identifiers refer to the same subject.  The AS vouches for an actor derived from `actor_token`.  The issued token alone does not establish endorsement by the `subject_token` issuer.

The AS MUST NOT rewrite `client_id`, `azp`, or another client identifier to represent delegation.  A JWT access token's `client_id` identifies the client that requested it ({{Section 4.3 of RFC8693}}).

Issuers MUST NOT copy unrecognized top-level input claims unless designated for unchanged propagation by specification or local policy.  The signature then attests only to presence in the input.  The defining specification governs origin and verification evidence.  For inherited actor members, see {{constructing-the-issued-chain}}.

Delegated JWT access tokens conform to {{RFC9068}}.  Issued JWT assertion grants MUST conform to {{RFC7523}} and their grant profile.  Both carry the [issued chain](#constructing-the-issued-chain).

When issuing a refresh token alongside a token carrying `act`, the AS MUST record with the grant the chain, known omissions and any omission signal needed on refresh.  For accompanying sender-constrained delegated access tokens, the AS MUST retain trusted state identifying the established outermost actor key or certificate.

# Token Exchange {#token-exchange}

For an [applicable](#applicability) exchange, the AS follows {{RFC8693}} and the [issuance procedure](#issuing-a-delegated-token).  The AS MUST reject the request with `invalid_request` unless it recognizes exactly one supported type for each input and permits its use as [subject token](#subject-tokens) or [actor token](#actor-tokens), as presented.

For the [permitted roles](#applicability), `subject_token_type`, `actor_token_type` and `requested_token_type` use the prefix `urn:ietf:params:oauth:token-type:` with the following suffixes.

*  `jwt` for [JWT client assertions](#jwt-client-assertion) and [JWT assertion grants](#jwt-assertion-grants), unless the grant profile specifies another type for its grants.
*  `access_token` for access tokens.
*  `id_token` for ID Tokens.
*  `refresh_token` for refresh tokens.

For JWT access tokens in either role, the AS applies {{Section 4 of RFC9068}} and checks `nbf` when present ({{RFC7519}}).  It replaces the RS audience check with the [subject](#jwt-access-token) or [actor](#jwt-access-token-as-actor-credential) audience check.  It MUST NOT reject a token solely because `aud` omits the token endpoint.

Subject to [authorized rebind](#presenter-transitions), the AS MUST enforce each input's applicable authorization and proof rules, including top-level `cnf` and constraints in trusted state.  A request for output binding alone cannot satisfy an input constraint.  The AS MUST reject the exchange with `invalid_request` in either of the following cases.

*  A sender-constrained input lacks applicable authorization or proof rules.
*  The exchange requires DPoP proofs for two different keys and no implemented extension specifies how to convey and validate both.

## Subject Tokens {#subject-tokens}

The AS MUST establish the subject and any applicable chain and binding from the validated `subject_token` or its trusted grant state.  The table limits [presenter transitions](#presenter-transitions) and issued scope.

| Subject token | Continuation | Rebind | Scope ceiling |
|---|---|---|---|
| [JWT assertion grant](#jwt-assertion-grant) | Allowed | Only if unbound | Asserted scope or, if absent, scope available at redemption |
| [JWT access token](#jwt-access-token) | Allowed | Can supersede binding | Granted scope |
| [ID Token](#id-token) | Prohibited | Allowed | Local subject authority limited by any `actor_token` scope |
| [Refresh token](#refresh-token) | Prohibited | Requires proof of any binding | Authorized grant scope unless a specification determines authority for the target |
{: title="Subject Token Rules by Type"}

The scope ceilings and the following scope rules apply unless the request and its input convey authority solely through another mechanism.  That mechanism's specification then determines available authority.  The [Delegation Check](#delegation-check) still applies.

Issued scope MUST NOT exceed the ceiling.  The AS MUST reject the request with `invalid_scope` if no scope remains before actor restrictions or, for delegated exchange with a ceiling, if the AS cannot establish coverage of every issued permission.  Coverage across scope vocabularies requires a local policy mapping.

### JWT Assertion Grant {#jwt-assertion-grant}

The grant profile's redemption restrictions apply to use as `subject_token`, including on rebind.

### JWT Access Token {#jwt-access-token}

On a [rebind](#presenter-transitions) that supersedes a sender constraint on the token without the proof that the constraint requires, the AS MUST reject the request with `invalid_client` ({{Section 5.2 of RFC6749}}) if client authentication is missing or fails.  After authentication succeeds on such a rebind, an audience qualifies for the check below only if trusted configuration identifies the requester as the RS named by that audience or authorizes it to exchange this issuer's tokens for that RS.

For every JWT access token `subject_token`, the AS MUST reject the request with `invalid_request` if the token lacks `sub` or if no `aud` value identifies an audience that local policy allows this requester to use for `subject_token` inputs from this issuer.

### ID Token {#id-token}

An ID Token establishes only the subject.  The AS validates the token under {{OpenID.Core}}, treating the authenticated client as the Relying Party for audience validation.  The AS MUST reject the request with `invalid_client` ({{Section 5.2 of RFC6749}}) if client authentication is missing or fails.  After successful client authentication, the AS MUST reject the request with `invalid_request` if the ID Token carries `act` or if no `aud` value [identifies the client](#identifier-reconciliation).

### Refresh Token {#refresh-token}

The AS MUST NOT accept another issuer's refresh token or any refresh token as `actor_token`.

The AS MUST validate the refresh token, including its expiration and revocation status.  A valid signature alone is insufficient.  The AS MUST recover the subject, authorized scope and any recorded chain from trusted grant state, including state it integrity-protected within the token.  The recorded chain is the inbound chain for [issuance](#issuing-a-delegated-token).

The AS MUST reject the request with `invalid_request` unless the AS's rules for the refresh token's client binding, sender constraint, rotation and cross-client presentation permit this use by the requester.

## Actor Tokens {#actor-tokens}

An `actor_token` MUST identify the new actor: in its top-level `sub` for a type that this document defines, or as its [companion profile](#extension-points) specifies.  It does not by itself authorize delegation ({{delegation-check}}).

The AS MUST reject the request with `invalid_request` if any of the following holds.

*  The credential carries `act` or the AS does not trust its issuer for actor identity.
*  Policy requires a match to an inbound outermost actor and [reconciliation](#identifier-reconciliation) fails to establish it.
*  The issuer scopes `sub` by tenant and validated context does not identify the [tenant namespace](#identifying-the-actor) in which `sub` is unique.
*  A JWT access token lacks top-level `cnf` and `sub` does not [identify the authenticated client](#identifier-reconciliation).
*  A JWT assertion grant lacks top-level `cnf` and neither authenticated client matching nor a grant-profile method establishes that `sub` identifies the requester.

Actors sharing a registration SHOULD present individual credentials.  A client assertion identifies only the shared client.

### JWT Client Assertion {#jwt-client-assertion}

A JWT `actor_token` is a client assertion if either condition holds.

*  It also serves as `client_assertion` with `client_assertion_type` of `urn:ietf:params:oauth:client-assertion-type:jwt-bearer` and `sub` equal to the authenticating client's `client_id`.
*  Both `iss` and `sub` equal the authenticated client's `client_id` ({{Section 5.2 of RFC7521}}).

A client assertion establishes the client as actor.  The AS validates it under {{RFC7523}} and MUST verify all of the following.

*  The assertion's `iss` is a client registered with the AS.
*  The assertion's `sub` equals that client's `client_id`.
*  The client signed with its private key and the signature verifies under its registered public key.
*  Local policy permits that client's assertion as an actor credential.

For one assertion serving as both `client_assertion` and `actor_token`, the AS MAY use the client authentication already performed to derive the actor.  The checks above still apply.  The AS MUST NOT reject the `actor_token` as a replay of the `client_assertion`.

If client authentication fails, including when the assertion also serves as `actor_token`, the AS MUST reject the request with `invalid_client` ({{Section 5.2 of RFC6749}}).  After successful client authentication, the AS MUST reject the request with `invalid_request` if the `actor_token` fails validation or any check above.

### JWT Access Token as Actor Credential {#jwt-access-token-as-actor-credential}

The AS MUST reject the request with `invalid_request` unless an `aud` value identifies an accepted actor-credential audience.  For a sender-constrained token, the AS MUST also establish under the credential profile or its agreement with the issuer that the bound presenter is the party identified by `sub`, or reject the request with `invalid_request`.  For example, an access token can identify a resource owner in `sub` while binding the token to a client's key ({{Section 2.2 of RFC9068}}).

For a token with top-level `cnf`, a DPoP proof in the request that the AS validates under {{Section 4.3 of RFC9449}} and whose key matches `cnf.jkt`, or mutual TLS with a certificate matching `cnf.x5t#S256` ({{Section 3 of RFC8705}}), proves possession of the token's key or certificate.

### JWT Assertion Grant as Actor Credential {#jwt-assertion-grant-as-actor-credential}

The AS MUST reject the request with `invalid_request` unless `sub` identifies the party presenting the assertion.  Naming a redeemer does not establish that association.  The AS applies the grant profile's rules for establishing it or, absent such rules, its agreement with the issuer.  The grant profile's redemption and output restrictions apply in this role where that profile specifies.

## "may_act" (Authorized Actor) Claim {#may-act-authorized-actor-claim}

In a validated `subject_token`, `may_act` ({{Section 4.4 of RFC8693}}) MAY satisfy the [Delegation Check](#delegation-check) for an [independently established actor](#identifying-the-actor) only if local policy trusts the `subject_token`'s issuer to assert `may_act` for this subject and the claim's canonical identifier [matches](#identifier-reconciliation) the actor, using any validated tenant context from that token.  Naming the authenticated client does not establish it as the actor.  The AS MUST NOT copy `may_act` into an issued token.

For example, if policy requires the client to become a new actor, mTLS client authentication and a matching `may_act` alone leave that requirement unmet.  The AS returns [`actor_unauthorized`](#presenter-transitions).

The canonical identifier is (`may_act.iss`, `may_act.sub`).  If `may_act.iss` is absent, the `subject_token`'s `iss` takes its place.  If both are absent, there is no canonical identifier.  For a present but invalid `may_act.iss` (not a StringOrURI), the AS MUST NOT use the claim and MUST NOT fall back to the `subject_token`'s `iss`.

## Presenter Transitions {#presenter-transitions}

A Token Exchange is delegated when it establishes a new actor or carries an inbound chain.

Even if continuation is possible, the AS MUST reject the request with `actor_unauthorized` when all three conditions hold.

*  Local policy requires the client to become a new actor.
*  Any [actor credential](#actor-tokens) that the request presents is valid.
*  No [source of a new actor](#identifying-the-actor) establishes the client as that actor.

For non-delegated exchange, the AS follows {{RFC8693}} and local policy and MUST verify the requester's proof of possession for any top-level `subject_token` binding.

For delegated exchange, the AS MUST apply exactly one of the following transitions [permitted for the input type](#subject-tokens).  It MUST reject the request with `invalid_request` if none applies.  Continuation requires that no new actor was established.

*  Bound continuation.  The `subject_token` is bound.  The AS MUST verify the requester's proof against that binding.  Bound output retains that binding.  The AS MAY remove it only if local policy and all applicable input, request and output rules permit removal.
*  Bearer continuation.  The `subject_token` is unbound.  The AS MUST verify that the authenticated requester [matches](#identifier-reconciliation) its outermost actor.  The output remains unbound.
*  Rebind.  The AS establishes a new actor and MUST verify the new presenter's proof for bound output ({{delegated-pop-validation}}).  All [subject token conditions](#subject-tokens) apply.  The AS can dispense with proof of the `subject_token` binding only where its type permits superseding that binding and no other applicable rule requires proof.

After any actor, actor proof or delegation check fails, the AS MUST NOT fall back to non-delegated issuance in any of these cases.

*  The request includes `actor_token` or a companion-defined credential or parameter for establishing a new actor.
*  The request carries an inbound chain.
*  The request requires the client to become a new actor.

# JWT Assertion Grants {#jwt-assertion-grants}

A JWT assertion grant request presents a JWT authorization grant ({{RFC7521}}) in the `assertion` parameter using `urn:ietf:params:oauth:grant-type:jwt-bearer` ({{Section 2.1 of RFC7523}}) or a grant type defined for that purpose by an applicable specification.  The grant profile and client registration can restrict that choice.

## Validating the Assertion {#validating-the-assertion}

For redemption and either [Token Exchange](#token-exchange) input role, the AS MUST validate the assertion under {{Section 3 of RFC7523}} and its grant profile.  The AS MUST distinguish grants from other JWTs under the grant profile or, absent one, its agreement with the issuer ({{Section 3.12 of RFC8725}}).  Client authentication assertions follow [Actor Tokens](#actor-tokens) only when also presented as `actor_token`.

## Delegation in the Assertion {#delegation-in-the-assertion}

For an assertion carrying `act`, the AS MUST [validate the chain](#validating-an-inbound-chain).  It MUST reject the assertion as an [invalid input](#token-endpoint-errors-by-operation) unless local policy under the AS's agreement with the issuer trusts that issuer to assert delegation from the subject to the outermost actor.  The [Delegation Check](#delegation-check) separately evaluates local authorization.

The AS MUST also reject the assertion if either condition holds.

*  Trusted namespace information identifies the issuer as the outermost actor.  Equality of `iss` with `act.iss` or `act.sub` alone is insufficient.
*  The AS does not accept prior actors and finds a nested `act` or a recognized signal of their omission.

On redemption, the AS carries the chain forward.  If the delegated assertion is unbound, the AS MUST reject that request as an [input-validation failure](#token-endpoint-errors-by-operation) unless an authenticated client [matches](#identifier-reconciliation) the outermost actor or the assertion names the authenticated client as an authorized redeemer under the grant profile.  Permission to redeem establishes neither actor identity nor the right to continue in Token Exchange.

## Assertion Binding {#assertion-binding}

The applicable grant binding specification determines how to select a binding at issuance, whether an input proof also requests that binding and which bindings can be issued at redemption.  For example, {{Sections 2, 3, and 4 of JWT-GRANT-POP}} cover confirmation methods, grant type selection, proofs and error responses.

Where the grant type, grant profile or AS policy requires grant binding, the AS MUST reject an assertion that is unbound or lacks the required confirmation method.  For any use of a bound assertion, the AS MUST verify possession against the issuer's binding under rules applicable to that operation or reject the assertion.  An output proof alone cannot satisfy this check.

[Presenter Binding](#delegated-pop-validation) also applies.  On redemption of an unbound delegated assertion, the AS MUST honor a request for output binding or reject the request.  If the AS cannot associate the requested key with the outermost actor, it returns `invalid_request`.

## Assertion Replay {#assertion-replay}

The applicable grant rules and AS policy govern reuse.  Unless either expressly permits reuse, the AS SHOULD limit an unbound assertion carrying `act` to a single use.

The AS MUST enforce applicable use limits across redemption and use as `subject_token` or `actor_token`, including concurrent requests.  Changing roles or proving possession does not reset a limit.  Unless the grant profile specifies otherwise, only successful issuance counts as a use, so a nonce challenge does not consume a use.

# Authorization Code and Refresh Token Grants {#authorization-code-and-refresh-token-grants}

## Authorization Code Grant {#authorization-code-grant}

When an [independent delegation basis](#delegation-check) establishes that the client is a distinct actor for the resource owner, the issued token carries that client's [actor pair](#identifying-the-actor) in `act` regardless of requested scope.

A DPoP proof at redemption requests a DPoP-bound access token even when proving code binding ({{Section 10 of RFC9449}}).  Proof first presented there, even with Proof Key for Code Exchange (PKCE), cannot alone [establish the actor's key](#delegated-pop-validation).

## Refresh Token Grant {#refresh-token-grant}

On the `refresh_token` grant ({{Section 6 of RFC6749}}), the AS MUST carry the recorded chain and any recorded omission signal into the refreshed token unchanged, or reject the request.  It MUST NOT omit actors.  Expiry of a token carrying the chain is immaterial.  The check that a carried outermost actor does not identify the issued token's subject ({{constructing-the-issued-chain}}) still applies, as does the [Delegation Check](#delegation-check), with the [refresh denial](#refresh-denials) codes.

A DPoP proof requests a DPoP-bound access token even when proving refresh token binding ({{Section 5 of RFC9449}}).  [Actor key requirements](#delegated-pop-validation) govern delegated token `cnf` independently of the refresh token's client binding.

If the AS [recorded an actor key or certificate](#token-contents), it MUST verify fresh proof of possession and retain that binding on refresh unless one of the following applies.

*  The AS establishes that the authenticated client [is the recorded outermost actor](#identifier-reconciliation).  The usual [presenter binding rules](#delegated-pop-validation) apply.
*  The AS authenticates the same actor and binds the refreshed token to a replacement key or certificate under a companion profile.

If the AS cannot meet this requirement, it MUST reject the request with `invalid_request` unless a [more specific error](#proof-errors) applies.

# Resource Server Processing {#resource-server-processing}

## Validating a Delegated Request {#validating-a-delegated-request}

The RS uses the following procedure for a JWT access token or an active [introspection response](#token-introspection).  The RS evaluates the request as delegated if any of the following holds.

*  The JWT or response contains `act`.
*  The operation requires delegated access.
*  The RS uses introspection and the response contains `chain_complete`.
*  The RS uses introspection and has trusted token-specific information that the token was issued as delegated.

Otherwise, the RS can serve a non-delegated request even if `actor_profiles_required` lists a profile.

For delegated requests, the RS MUST perform these checks.

1.  Obtain validated claims by either method.

    *  Validate locally under {{Section 4 of RFC9068}}, checking `nbf` when present ({{RFC7519}}).
    *  Use the trusted introspection endpoint's active response to this RS's query ({{Sections 2.2 and 4 of RFC7662}}).

    Verify any sender constraint, including `cnf.jkt` ({{Section 7 of RFC9449}}) and `cnf.x5t#S256` ({{Section 3 of RFC8705}}).  Verify issuer trust for the claims, including the outermost (`act.iss`, `act.sub`) pair when both are valid StringOrURI values.
2.  Reject the token if it lacks `act` or its visible hops exceed the RS's depth limit.  Apply any [complete-chain requirement](#delegation-chains) that the RS's policy sets.

    Where [conformance is required](#applicability), apply [Actor Object](#actor-object) to every visible actor.  Otherwise handle nonconforming `act` by local rules without inferring semantics for absent claims.

    If the operation requires delegated access and the outermost actor lacks the pair from step 1, reject the token unless trusted local rules identify a current actor distinct from the subject.
3.  Reject the token if an outermost actor with the (`act.iss`, `act.sub`) pair from step 1 [identifies the subject](#actor-identity).
4.  If the outermost actor has the pair from step 1 or the operation requires delegated access, establish both of the following.

    *  The subject has authority for the operation.
    *  The current actor may exercise that authority for the subject.

    For the actor check, the RS can use a delegation authorizing the actor for the subject or the token's `scope` if the issuer is trusted to grant it for both together.  When local policy expects `client_id` or `azp` to identify the actor, the actor check includes [Identifier Reconciliation](#identifier-reconciliation).

A DPoP proof alone does not establish a sender constraint for a token without a top-level `cnf`.  When the request uses the DPoP authentication scheme, the RS applies {{Section 7.1 of RFC9449}}.  A token whose `cnf` carries only confirmation methods that the RS does not support fails validation.

An actor denial occurs when the token meets any scope requirements of the operation, the subject has authority for the operation, and the step 4 actor check concludes without establishing that the actor may exercise that authority for the subject.

The following responses apply.

*  For a token that fails step 1, 2, or 3, the RS MUST reject it with HTTP 401 and `invalid_token` ({{Section 3.1 of RFC6750}}), except that a DPoP proof failure follows {{Section 7 of RFC9449}}.
*  If the token lacks a required scope or the subject lacks authority for the operation, the RS rejects the request as it would a non-delegated request.
*  For actor denial, the RS MUST return HTTP 403 with `actor_unauthorized` in the `error` attribute of the applicable `WWW-Authenticate` challenge (Bearer, {{Section 3 of RFC6750}}, or DPoP, {{Section 7.1 of RFC9449}}).

   When local policy requires concealing which authorization check failed, the RS MUST instead respond to an actor denial as it does when the subject lacks authority for the same operation, so that the status code, challenge, and body do not distinguish the two denials.
*  Temporary inability to decide is a server error (HTTP 5xx).  The client can retry.

Outside its trust domain, the RS MUST NOT disclose actor-specific reasons beyond the error code, even in `error_description`.

## Token Introspection {#token-introspection}

This section applies only to active introspection responses; {{Section 2.2 of RFC7662}} governs an inactive response.  An active introspection response for a delegated token contains the following members.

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
*  The AS MAY return `"chain_complete": true` only for an established complete issued chain returned in full.
*  In all other cases, the AS MUST omit `chain_complete`.

For audit, the RS can record whether the chain is complete, has known omissions or has [unknown completeness](#delegation-chains).

# Token Endpoint Errors {#token-endpoint-errors}

For the grants profiled here, the AS MUST return the following errors under {{Section 5.2 of RFC6749}} unless a more specific rule applies.  Input validation includes required identity matches (except `may_act`) and chain processing.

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

For the `refresh_token` grant, a failed issuer-trust or depth recheck or inability to reproduce the recorded chain makes the refresh token unusable.  If delegation, authority or completeness policy prevents refresh, the AS returns `invalid_grant` when no refresh can succeed and `invalid_scope` or `invalid_target` otherwise, according to the requested scope or resource.
{: #refresh-denials}

Grant and proof specifications govern their own errors, including nonce challenges ({{Section 8 of RFC9449}}).  In Token Exchange, the AS returns `invalid_target` when it declines a requested target and otherwise `invalid_request` for an assertion that is invalid or that its grant specification rejects ({{Section 2.2.2 of RFC8693}}).  On authorization code redemption or refresh, a missing required DPoP proof or a valid proof using the wrong key for a DPoP-bound code or refresh token gives `invalid_dpop_proof`.  Absent a specified error, failed input proof is an input-validation failure and an unsatisfied output binding gives `invalid_request`.
{: #proof-errors}

Failed client authentication takes precedence over actor validation.  Input-validation failures take precedence over delegation denials.  Unless client authentication failed, a temporary inability to decide, such as when a revocation service is unavailable, is a server error (HTTP 5xx), and the client can retry the request.

# Metadata {#metadata}

## Authorization Server Metadata {#authorization-server-metadata}

`actor_profiles_supported`:
: OPTIONAL.  JSON array of profile URIs in AS metadata ({{RFC8414}}).  The value `urn:ietf:params:oauth:actor-profile:base` indicates support for issuing delegated tokens under this profile.  It does not guarantee acceptance of a particular request.

## Protected Resource Metadata {#protected-resource-metadata}

`actor_profiles_required`:
: OPTIONAL.  JSON array of profile URIs in protected resource metadata ({{RFC9728}}).  An RS requiring this profile for delegated access SHOULD list `urn:ietf:params:oauth:actor-profile:base`.  Listed requirements apply resource-wide to delegated tokens.  Separate resource identifiers allow different requirements ({{Section 3.1 of RFC9728}}).

For delegated issuance, when the AS knows from configuration or this metadata that a resource the token covers requires one or more profiles, it MUST reject the request with `invalid_target` ({{Section 2 of RFC8707}}) unless it establishes that the token satisfies each of them.  An unrecognized required profile cannot be satisfied.  An opaque token requires a documented [introspection path](#token-introspection) providing equivalent actor information.

# Extension Points {#extension-points}

A companion profile, such as one defining a grant, credential or new actor source, can adopt this profile by reference.  It inherits the [issuance procedure](#issuing-a-delegated-token) and [recipient processing](#resource-server-processing).  For each new use, it MUST specify the following where existing specifications leave them open.

*  Recognition and validation, including issuer trust and disambiguation of shared type URIs.
*  Permitted operations and credential roles.
*  Identity, including any new actor source and pair derivation, and authority, including any scope ceiling.
*  Authorized presenters, requester authentication or association, input proofs and permitted transitions, including whether rebind supersedes a binding.
*  Additional lifetime, reuse, issuance and redemption restrictions, if any.

Before asserting a property of the entire chain, an issuer MUST establish that property for the issued chain.  For example, adding an actor can invalidate a claim that every hop has a receipt.  Independently verifiable evidence can still be carried under its specification.

Extensions MUST preserve the subject, actor pair semantics, retained actor order and top-level `cnf` association with the presenter.  They MUST NOT treat `act.iss`, nested `act` or `cnf` as independent evidence of earlier hops.

Implementations MUST ignore unknown claims, metadata and introspection members unless applicable policy or specification defines them.  Extensions MUST specify propagation and handling of absent top-level claims and, for actor evidence, alignment with visible actors after omission or filtering and interpretation of partial coverage.

# Security Considerations

## Forged and Untrusted Actor Claims {#forged-and-untrusted-actor-claims}

An attacker who can inject or forge `act` claims can impersonate any actor and exercise a subject's authority.  Recipients therefore validate the token and trust its issuer before reading actor claims ({{validating-an-inbound-chain}}, {{validating-a-delegated-request}}).  Granting foreign actors local rights without explicit trust extends the reach of a compromised issuer.  For example, a resource can trust a partner AS to assert actor identifiers in the partner's namespace while reserving its own namespace for local issuers.  A self-issued assertion signature authenticates the assertion without proving the subject delegated to the signer ({{delegation-in-the-assertion}}).

## Confused Deputy and Authorization Bypass

Checking only `sub` lets an unauthorized actor exercise the subject's rights.  A single [unchecked path](#validating-a-delegated-request), including introspection, can bypass actor policy.  Differences between documented and enforced paths can also mislead clients about `actor_profiles_required`.

## Subject Namespace Translation {#subject-namespace-translation}

Trust to translate `sub` into another namespace is separate from trust to sign tokens.  Translation is authoritative only within the translating issuer's trust context.  Upstream equivalence needs evidence such as a trust agreement or identity chaining.

## Presenter Binding Limits {#presenter-binding-limits}

A [named redeemer](#delegation-in-the-assertion) of an unbound assertion can hold a bearer token naming a different actor as presenter.

Where rebind supersedes a JWT access token's binding, a requester holding a leaked token could rebind it to an authorized actor without the prior presenter's proof.  The [requester check](#jwt-access-token) restricts rebind without proof to the audience RS or clients authorized by trusted configuration to exchange for that RS.  It cannot establish the prior presenter's consent.

When the authenticated client is the recorded actor, [refresh](#refresh-token-grant) can yield a bearer access token if [binding is optional](#delegated-pop-validation).  Authentication as a shared client alone cannot establish which worker is refreshing the token.

A valid proof shows that the presenter can use the bound key, not that only the outermost actor can.  When several actors can use one private key, or can obtain proofs from a signer that does not restrict them to the actor that a token names, any of them holding the token can satisfy its sender constraint.  This profile does not establish exclusive use of a key.  Deployment policy determines whether to require it, for example by giving each actor its own key, as in [Workers That Share a Client Registration](#workers-that-share-a-client-registration), or by using a signer that restricts key use to the actor that the token names.

## Delegation Revocation {#delegation-revocation}

Token Exchange does not generally propagate revocation ({{Section 2.1 of RFC8693}}).  A derived token or refresh grant can outlive an upstream delegation.  Short access token lifetimes limit exposure between authorization checks.  See [Delegation Check](#delegation-check) for the recommendation on revoked delegations.

# Privacy Considerations {#privacy-considerations}

A delegation chain can reveal user behavior, enterprise topology, software suppliers, and internal tool composition.  A stable actor pair can also let recipients correlate activity across audiences.  An issuer controls that disclosure through the audiences of its delegated tokens.  Issuers SHOULD include in an actor object they create only the optional information that the token's recipients need.  Inherited actor objects are carried unchanged unless omission is permitted ([Omitting Prior Actors](#omitting-prior-actors)), and introspection can filter inner actors for a particular recipient ([Token Introspection](#token-introspection)).

# IANA Considerations

## OAuth URI Registration {#oauth-uri-registration}

IANA is requested to register the following value in the "OAuth URI" registry:

*  URN: `urn:ietf:params:oauth:actor-profile:base`
*  Common Name: Delegated token conformance to the OAuth Actor Profile
*  Change Controller: IETF
*  Reference: [Protected Resource Metadata](#protected-resource-metadata) of this document

## OAuth Authorization Server Metadata Registry

IANA is requested to register the following value in the "OAuth Authorization Server Metadata" registry ({{RFC8414}}):

*  Metadata Name: `actor_profiles_supported`
*  Metadata Description: JSON array of profile identifier URIs whose profiles the AS can satisfy in the delegated tokens that it issues
*  Change Controller: IETF
*  Reference: [Authorization Server Metadata](#authorization-server-metadata) of this document

## OAuth Protected Resource Metadata Registry

IANA is requested to register the following value in the "OAuth Protected Resource Metadata" registry ({{RFC9728}}):

*  Metadata Name: `actor_profiles_required`
*  Metadata Description: JSON array of profile identifier URIs, each of which delegated access to the resource requires
*  Change Controller: IETF
*  Reference: [Protected Resource Metadata](#protected-resource-metadata) of this document

## OAuth Extensions Error Registry {#oauth-extensions-error-registry}

IANA is requested to register the following value in the "OAuth Extensions Error Registry" ({{Section 11.4 of RFC6749}}):

*  Error Name: `actor_unauthorized`
*  Error Usage Location: token error response, resource access error response
*  Related Protocol Extension: OAuth Actor Profile for Delegation
*  Change Controller: IETF
*  Reference: [Token Endpoint Errors](#token-endpoint-errors) and [Validating a Delegated Request](#validating-a-delegated-request) of this document

## OAuth Token Introspection Response Registry

IANA is requested to register the following value in the "OAuth Token Introspection Response" registry ({{Section 3.1 of RFC7662}}):

*  Name: `chain_complete`
*  Description: Boolean indicating whether the `act` chain in the introspection response is complete
*  Change Controller: IETF
*  Reference: [Token Introspection](#token-introspection) of this document

--- back

# Cross-Domain Delegation Example {#cross-domain-delegation-example}

The examples show only the members relevant to this profile and omit others, such as `exp` and `iat`.  Request parameters are shown one per line without URL encoding, and long lines are wrapped as {{RFC8792}} specifies.  AgentJKT and ToolJKT name the assistant's and the booking tool's keys; `cnf.jkt` carries their thumbprints.

| Party | Identifier |
|-------|------------|
| Alice | `https://idp.enterprise.example/users/alice` |
| Enterprise AS | `https://as.enterprise.example` |
| Travel assistant | `https://agents.enterprise.example/travel-assistant` |
| Travel provider AS | `https://as.travel-provider.example` |
| Booking tool (client) | `booking-tool` |
| Inventory service | `https://inventory.travel-provider.example` |
{: title="Parties in the Cross-Domain Example"}

## ID-JAG from the Enterprise AS {#id-jag-from-the-enterprise-as}

The assistant presents Alice's ID Token as `subject_token`.  The assistant's client assertion serves as both `client_assertion` and `actor_token` ([JWT Client Assertion](#jwt-client-assertion)), and its DPoP proof is for AgentJKT, the key to which the enterprise AS binds the ID-JAG:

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

The enterprise AS issues the following ID-JAG:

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

As ID-JAG requires, `client_id` names the assistant's client registration at the travel provider.  `act.sub` is the `sub` of the assistant's client assertion (its `client_id` at the enterprise AS), and `act.iss` is the enterprise AS ([Identifying the Actor](#identifying-the-actor)).

## Access Token for the Booking Tool {#access-token-for-the-booking-tool}

The assistant redeems the DPoP-bound ID-JAG using the `jwt-dpop` grant type, which ID-JAG requires for DPoP-bound grants ({{Section 4.4 of ID-JAG}}) and JWT Grant PoP replaces with `jwt-pop` ({{Section 1 of JWT-GRANT-POP}}).  It authenticates at the travel provider and presents a fresh DPoP proof for AgentJKT.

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

Under [JWT Assertion Grants](#jwt-assertion-grants), the travel provider AS carries the chain unchanged into an access token that is still bound to AgentJKT:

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

If the enterprise AS instead issues an unbound ID-JAG, the travel provider AS authenticates the assistant and checks the grant's `client_id` to establish its right to redeem.  The AS still validates the delegation and preserves `act`.  Naming the assistant as redeemer alone would not establish an actor key.

## Access Token for the Inventory Service {#access-token-for-the-inventory-service}

The access token names the booking tool's API as its audience and is bound to the assistant's key, AgentJKT.  To call the inventory service, the booking tool needs a token for that service.

The booking tool exchanges the token at the travel provider AS.  It presents its client assertion as both `client_assertion` and `actor_token` and supplies a DPoP proof for its own key, ToolJKT.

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

The AS authenticates the tool and uses trusted configuration to identify it as the RS for the token's `aud`.  This permits the [exchange without proof of AgentJKT](#jwt-access-token).  The exchange alone does not establish the assistant's consent to the handoff.

The exchange is a presenter rebind ([Presenter Transitions](#presenter-transitions)).  The AS confirms that the tool may act for Alice, adds it as the outermost actor over the inbound chain, and binds the token to ToolJKT, which the tool's client authentication and DPoP proof establish as its key ([Presenter Binding](#delegated-pop-validation)).

The access token's `booking:create` scope sets the ceiling.  For the inventory service, this AS's policy maps `booking:create` to `inventory:check`, because checking inventory there is within the authority to create a booking ([Subject Tokens](#subject-tokens)):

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

`act.sub` is the tool's `client_id`, and `act.iss` is the AS at which it is registered ([Identifying the Actor](#identifying-the-actor)).  The inventory service authorizes Alice and the booking tool.  The assistant is [prior-actor context](#validating-an-inbound-chain) for audit.

Suppose the enterprise AS guarantees that the assistant was the first actor and the travel provider AS guarantees preservation of the full chain.  If the inventory service trusts both guarantees for this token, it can treat the chain as complete.  Without evidence of [completeness](#delegation-chains), the same two visible actors leave earlier history unknown.  A service requiring complete history then rejects the token with `invalid_token`.

# Service-to-Service Delegation Example {#service-to-service-delegation-example}

A billing job runs as a workload, and a report worker acts for it.  Both the subject and the actor are workloads, and the resource authorizes them as a pair.

| Party | Identifier |
|-------|------------|
| Billing job (subject) | `https://workloads.example.com/billing-job` |
| Report worker (actor) | `https://workloads.example.com/report-worker` |
| AS | `https://as.example.com` |
| Reports API | `https://reports.example.com` |
{: title="Parties in the Service-to-Service Example"}

The billing job gives the report worker a bearer access token for the Reports API.  The AS permits the worker to exchange tokens for that audience.  The worker exchanges it at the AS, presenting its client assertion as both `client_assertion` and `actor_token` ([JWT Client Assertion](#jwt-client-assertion)), and a DPoP proof for its key, WorkerJKT.  In this presenter rebind, the AS issues a token bound to WorkerJKT:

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

The Reports API validates the token and the DPoP proof for WorkerJKT.  It then makes both checks of step 4 of [Validating a Delegated Request](#validating-a-delegated-request): the billing job holds `reports:generate`, and local policy lets the report worker exercise it for the billing job.  If that policy names only the billing job, a token in which the same worker acts for another job fails the actor check.  The Reports API rejects that token with `actor_unauthorized`, although the worker's own credentials are valid.

Local policy authorizes the report worker to run a long report job that can outlast the billing job's access token.  The AS therefore also returns a refresh token ({{Section 2.2.1 of RFC8693}}) and records the `act` chain for the grant ([Token Contents](#token-contents)).  The worker is a confidential client, so the refresh token is bound to that client, not to WorkerJKT ({{Section 5 of RFC9449}}).  To refresh, the worker authenticates with a new client assertion and presents a new DPoP proof for WorkerJKT:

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

The AS authenticates the recorded actor, verifies the proof for WorkerJKT and issues a fresh token with the same `act` and `cnf`:

~~~json
{
  "iss": "https://as.example.com",
  "sub": "https://workloads.example.com/billing-job",
  "aud": "https://reports.example.com",
  "client_id": "https://workloads.example.com/report-worker",
  "jti": "q4t8v1",
  "scope": "reports:generate",
  "cnf": { "jkt": "q3Vb8NrT0xLw5kYh2PcZ..." },
  "act": {
    "sub": "https://workloads.example.com/report-worker",
    "iss": "https://as.example.com"
  }
}
~~~

If the AS knows the recorded chain is lost, it returns `invalid_grant`.

## Workers That Share a Client Registration {#workers-that-share-a-client-registration}

In a variation of this flow, two report workers run under one client registration, `report-service`, and each authenticates as that client.  Each worker presents as `actor_token` a JWT access token that `https://idp.example.com` issued to it, addressed to the AS and bound to the worker's own key ([JWT Access Token as Actor Credential](#jwt-access-token-as-actor-credential)), and sends a DPoP proof for that key.  The Reports API's policy lets only worker A act for the billing job:

| Claim or outcome | Worker A | Worker B |
|---|---|---|
| `client_id` | `report-service` | `report-service` |
| `act.iss` | `https://idp.example.com` | `https://idp.example.com` |
| `act.sub` | `worker-a` | `worker-b` |
| `cnf.jkt` | WorkerAJKT | WorkerBJKT |
| Reports API | Accepts | HTTP 403, `actor_unauthorized` |
{: title="Workers Sharing a Client Registration"}

Suppose the AS also issues a refresh token for worker A.  Worker B cannot obtain a bearer token naming A by presenting that refresh token and authenticating as `report-service`.  [Refresh](#refresh-token-grant) in this example requires proof of WorkerAJKT.

Had each worker presented the shared client's assertion as `actor_token`, both tokens would carry the same (`act.iss`, `act.sub`), and the Reports API could not tell the workers apart ([Actor Tokens](#actor-tokens)).

## Workload Authorization Grant as Actor Credential {#workload-actor-example}

A companion profile could permit a Workload Authorization Grant ({{WAG}}) as `actor_token`.  Suppose the profile requires the issuer to bind each grant to the named worker's key and specifies how the worker proves possession in the exchange.  The AS verifies that proof, derives the actor from the grant's `iss` and `sub` and independently checks the worker's authority to act for the billing job.  The worker's identity is independent of any OAuth client registration.  Without permission for this role or evidence tying the requester to the worker, the exchange fails.

# Open Questions for the Working Group {#open-questions-for-the-working-group}

\[\[ To be removed from the final specification \]\]

1.  Should this profile or a companion define JWT signals for complete or omitted history?  Should selective disclosure and evidence of prior hops remain separate?

2.  Should a client use `urn:ietf:params:oauth:token-type:jwt` for another issuer's JWT access token in [Token Exchange](#token-exchange)?  The draft uses `urn:ietf:params:oauth:token-type:access_token` in both roles ({{Section 3 of RFC8693}}).
3.  Do deployments need two DPoP proofs in one exchange for a client-bound refresh token and a workload-bound JWT assertion grant as `actor_token`?  Should the base support that case?
4.  Is a stable identifier for a delegation or grant needed here or in a separate specification?
5.  Which, if any, of the [metadata parameters](#metadata) are needed for interoperability?
6.  Does any delegation scenario need stricter replay protection than the grant profile provides?
7.  Should the [authorization code grant](#authorization-code-grant) remain in the base profile?

# Acknowledgments
{:numbered="false"}

The author thanks the OAuth Working Group for the specifications on which this profile builds.

# Document History
{:numbered="false"}

\[\[ To be removed from the final specification \]\]

-03

* Narrowed the base to actor representation, chain propagation, presenter binding, and resource server validation, and left multi-target Token Exchange requests to the underlying specifications.
* Removed the Transaction Token and Transaction Token Service rules, workload credentials, `sub_profile`, and `entity_profiles_supported`.
* Rewrote the processing as one issuance procedure for every grant, with each grant section defining only its inputs, and removed the deployment and capability-signaling guidance.
* Applied the profile only where it is required or elected, and only to inputs that have a validation profile.
* Rejected an actor that identifies the subject, and made client-based actor identifiers stable, unique across tenants, and valid as `act.sub`.
* Bound tokens only to a key established as the actor's, including on refresh from retained grant state, and required binding when it is requested and established.  Required proof and continued binding on refresh when the client cannot be identified as the recorded actor and the grant records an actor key.
* Gave each subject token type its continuation, rebind, and scope-ceiling rules, with the grant's authorized scope as a refresh token's default ceiling.
* Removed the `may_act` path: in Token Exchange, only an `actor_token` or a companion-defined source establishes a new actor, and `may_act` can only authorize it.
* Accepted a JWT assertion grant as an `actor_token` when its `sub` identifies the party that presents it, and applied grant use limits across input roles.
* Limited rebind of a sender-constrained JWT access token without proof of its binding to the resource servers in its `aud` and the clients authorized to exchange tokens for them.
* Limited a delegated token's authority to what the outermost actor may exercise for the subject.
* Added a redeemer check for unbound assertion grants and a proof requirement for bound ones, and separated issuer authority from local actor policy.
* Rejected self-issued delegated assertion grants.
* Recommended single use for unbound delegated assertions unless reuse is expressly permitted.  Defined when a use counts.  Left assertion identifiers to the grant profile and key-bound grant processing to the applicable binding specification, moved ID-JAG to the informative references and removed the JWT-DPoP grant reference.
* Permitted prior-actor omission only under an omission extension, required positive evidence of chain completeness, treated a recorded refresh chain as grant state, and required evidence that any total-depth limit is met, including hidden actors.  Left the coverage of prior-hop revocation checks to deployment or profile policy.
* Required the resource server to authorize the subject and outermost actor for delegated access, left ordinary scope and subject denials to the resource's existing rules, left the content of an inactive introspection response to {{RFC7662}}, and let the resource server conceal an actor denial as a subject denial.
* Specified actor errors and left proof and grant errors to the applicable specifications.
* Replaced `actor_profile_required` and `actor_profile_token_exchange` with `actor_profiles_required` and `actor_profiles_supported`, and registered `urn:ietf:params:oauth:actor-profile:base`.  Removed separate grant-profile signaling and allowed equivalent introspection for opaque tokens.
* Widened the companion extension points into shared requirements, and allowed copying an unrecognized claim into an issued token only under a defined propagation rule.

-02

* Added Omitting Prior Actors: chains stay complete by default, and a profile or trust agreement can permit omitting inner actors, never the outermost actor or `act`.
* Consolidated processing: one table for the issued `act`, one presenter-transition table, Common Issuance Rules, one resource server procedure, and a four-step Token Exchange procedure.
* Cited ID-JAG -06 and, as a normative reference, the JWT-DPoP grant draft for `jwt-dpop` redemption and its errors.
* Rejected any refresh token issued by another AS as a Token Exchange input and prohibited rebind of DPoP- or mTLS-bound assertion grants, confirmed the actor's authorization on every rebind, limited output binding in a JWT assertion grant request with an unbound assertion to the outermost actor's key, and prevented bearer fallback when the recipient cannot validate the token's confirmation method.
* Added requester checks on JWT access token and Transaction Token `subject_token`s and an accepted `aud` on a JWT access token `actor_token`, and classified self-issued grants from trusted issuer and namespace information.
* Defined when profile conformance is required, required `act` on an authorization code token issued under an independent delegation basis, and stated resource server actor authorization as one conditional requirement.
* Pinned error precedence and `invalid_target` for an unmet `actor_profile_required`, and consumed a grant's (`iss`, `jti`) only when a token is issued.
* Made `sub_profile` optional, and added companion-profile extension points for token types and sources of a new actor.
* Removed migration and token-lifetime guidance, made other operational and most privacy guidance descriptive, moved the full examples to the repository, and added concise examples.

-01

* Restructured the text so that each rule has one home and dependencies are cited rather than restated, with tables for claim roles, token types, and error mappings and one processing algorithm for Token Exchange inputs, and removed the Conformance section.
* Revised the Introduction to state what Token Exchange leaves open and the ID-JAG extension point this profile fills, and added hop and visible-hop terminology.
* Reworked continuation and rebind, rejected delegated requests that fit neither, issued without `act` for requests that are not delegated, and kept a refresh token's recorded chain on Token Exchange and on the `refresh_token` grant.
* Kept nested `act` informational for access control, per {{Section 4.1 of RFC8693}}.
* Tied grant replay protection to an enforced grant-level sender constraint and the (`iss`, `jti`) pair, and required `jti` in assertion grants.
* Aligned error codes with {{Section 2.2.2 of RFC8693}} and {{Section 3.1 of RFC7523}}, with `actor_unauthorized` for actor-policy denials.
* Set an ID-JAG's `aud` to the Resource Authorization Server's issuer identifier, capped the scope issued from an assertion-grant `subject_token`, and required an ID Token's `aud` to match the authenticated client.
* Required resource servers to identify the outermost actor by its (`act.iss`, `act.sub`) pair, to require `iss` on every visible actor object when conformance is required, and to enforce the depth limit.
* Removed BCP 14 keywords from guidance no other party can observe, made {{RFC6749}}, {{RFC7800}}, {{OpenID.Core}}, and {{ID-JAG}} normative, and aligned the examples on one travel scenario.

-00

* Initial version.
