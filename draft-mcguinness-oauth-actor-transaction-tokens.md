---
title: "OAuth Actor Profile for Transaction Tokens and Workload Credentials"
abbrev: "Actors in Transaction Tokens"
category: std
docname: draft-mcguinness-oauth-actor-transaction-tokens-latest
submissiontype: IETF
number:
ipr: "trust200902"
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
  latest: "https://mcguinness.github.io/draft-mcguinness-oauth-actor-profile/draft-mcguinness-oauth-actor-transaction-tokens.html"

author:
 -
    fullname: Karl McGuinness
    organization: Independent
    email: public@karlmcguinness.com

normative:
  RFC6749:
  RFC7800:
  RFC8693:
  RFC9449:
  I-D.ietf-oauth-transaction-tokens:
  I-D.ietf-wimse-identifier:
  I-D.ietf-wimse-workload-creds:
  I-D.ietf-wimse-wpt:
  ACTOR:
    title: "OAuth Actor Profile for Delegation"
    author:
      fullname: Karl McGuinness
    seriesinfo:
      Internet-Draft: draft-mcguinness-oauth-actor-profile
    target: https://mcguinness.github.io/draft-mcguinness-oauth-actor-profile/draft-mcguinness-oauth-actor-profile.html

...

--- abstract

This document applies the OAuth Actor Profile for Delegation to Transaction Tokens and workload identity credentials. It specifies how an issuer derives a workload actor identifier, how a Transaction Token Service authenticates the requester and carries a delegation chain, and how a resource server validates the result.

--- middle

# Introduction

A service can receive a delegated access token at its API and then call another service to complete the transaction. The Transaction Token identifies the requesting workload. When that workload acts for a subject, the downstream service also needs to know who authorized the operation and which workload may exercise that authority.

{{ACTOR}} defines actor identity, chain construction, presenter binding, and authorization. This document supplies the credential and token rules needed to apply those procedures to {{I-D.ietf-oauth-transaction-tokens}}. An authorization server can also use the workload credential rules with an ordinary JWT access token output.

{::boilerplate bcp14-tagged}

AS and RS denote authorization server and resource server. TTS denotes a Transaction Token Service. The terms *current actor*, *continuation*, and *rebind* have the meanings in {{ACTOR}}.

# Workload identity credentials {#workload-identity}

A JWT workload identity credential can serve as an `actor_token` with `actor_token_type=urn:ietf:params:oauth:token-type:jwt`. The AS MUST recognize exactly one implemented actor-credential profile. The credential must name the workload in `sub` and must not contain `act`. Validate it under its credential profile and establish that the issuer is trusted for the workload identity.

| Credential | Actor pair |
|---|---|
| WIMSE workload identity token | Normalize its `sub` under {{Section 4.3 of I-D.ietf-wimse-identifier}}. Use the Workload Identifier Origin of that identifier as `act.iss` and the normalized identifier as `act.sub`, whether or not the credential contains `iss`. |
| Other workload JWT | Use its `iss` as the namespace and its `sub` as the identifier. If `iss` is absent, use the namespace defined by the credential profile. Reject with `invalid_request` if that namespace cannot be established. |

The Workload Identifier Origin consists of the scheme and trust domain ({{Section 4.6 of I-D.ietf-wimse-identifier}}). For example, the origin of `wimse://example.com/billing` is `wimse://example.com`. The WIMSE credential issuer is identified by `iss` when present. Without `iss`, validate with the trust anchors configured for the trust domain of `sub` under {{I-D.ietf-wimse-workload-creds}}. Selecting the namespace does not establish issuer trust. The tenant-uniqueness rule in {{ACTOR}} applies to tenant-local identifiers.

The AS MUST validate any proof the credential requires, including for bearer output. When a Workload Proof Token (WPT) accompanies a workload credential used as the actor token, the AS MUST verify that its `wth` covers that credential ({{Section 2 of I-D.ietf-wimse-wpt}}). A mismatch yields `invalid_request`. If the same proof fails client authentication, the client-authentication error takes precedence.

On rebind to a sender-constrained output, the requester must also demonstrate possession of the actor's key under the output's proof mechanism. For a WIMSE credential the key is in `cnf.jwk`. A WPT validates possession for the workload credential. DPoP-bound output additionally requires a DPoP proof {{RFC9449}}. A deployment that defines WPT as its Transaction Token proof can use it for both purposes.

# Transaction Tokens as inputs {#txn-token-as-subject-token}

The subject token type is `urn:ietf:params:oauth:token-type:txn_token`. Validate signature, audience, time validity, and trust in the issuing TTS under {{I-D.ietf-oauth-transaction-tokens}}. A delegated Transaction Token MUST identify its issuer in `iss`. A non-delegated token can omit it only if all recipients know the issuer out of band.

The token establishes the subject, any subject classification, its actor chain, its presenter binding, and the authority represented by its transaction context. It permits continuation. Rebind supersedes the input binding, subject to all of the following checks:

* Authenticate the requester and establish the new actor under {{ACTOR}}.
* Verify that policy permits this requester to exchange a token from this TTS, for this token's audience and any transaction context required by the deployment. An audience identifying the trust domain does not establish that permission. Reject with `invalid_request` if the requester lacks permission.
* Limit the output to the authority of the input, including when translating transaction permissions into access token scopes. The AS MUST NOT carry `req_wl` into a JWT access token.

# Issuance at a TTS {#transaction-token-output-rules}

For a JWT assertion grant, JWT access token, or Transaction Token used as a subject token, the TTS authenticates the requester under {{Section 11.5 of I-D.ietf-oauth-transaction-tokens}}. It validates the inputs and selects the presenter transition under {{ACTOR}}. An assertion grant's restrictions also apply here. In particular, only the Resource Authorization Server identified by an ID-JAG can accept it.

* **Continuation.** The TTS MUST authenticate the requester as the current presenter. For a delegated input, reject with `invalid_request` unless the requester identifies the same entity as the outermost actor. Verify any required input proof. Bearer continuation retains the bearer presenter. If the deployment requires bound output, reject that continuation with `invalid_request`.
* **Rebind.** Establish the actor from its credential or an applicable extension and authorize it to act for the subject. The authenticated-client `may_act` path of the base profile is unavailable at a TTS. A delegated request that meets no presenter transition fails with `invalid_request` under {{ACTOR}}. A trusted `may_act` can authorize an actor already established by its credential.
* **Authority.** Keep the issued scope within the authority represented by the subject token ({{Sections 9.2 and 13.6 of I-D.ietf-oauth-transaction-tokens}}). If the TTS cannot establish that ceiling after completing the evaluation, reject with `invalid_scope`. A temporary evaluation failure is a server error.

The TTS MUST reject with `invalid_request` if it cannot retain the subject's identity. On replacement of a Transaction Token it MUST keep the `sub` value unchanged or reject with `invalid_request`. It applies the base output-chain rules, including the difference between re-establishing the same actor and adding a different one. A TTS MUST NOT omit actors. It carries forward any omission marking it recognizes under the agreement governing the chain.

## Output claims {#transaction-tokens}

| Claim | Requirement |
|---|---|
| `iss` | Identify the TTS in every token carrying `act`. |
| `req_wl` | Identify the authenticated requesting workload as specified by Transaction Tokens. On rebind the TTS MUST establish that `req_wl` and the new outermost actor pair identify the same entity. |
| `act` | Include a conforming chain exactly when a distinct actor is authorized for the subject. A difference between `req_wl` and `sub` alone does not establish delegation. |
| `cnf` | For a sender-constrained token, identify the current actor's binding in the top-level `cnf` {{RFC7800}}. The deployment profile defines the confirmation method and presenter proof. |

The requested token type is `urn:ietf:params:oauth:token-type:txn_token`. The exchange response uses `token_type=N_A` under {{Section 2.2.1 of RFC8693}}. If a proposed key cannot be established as the actor's, the TTS MUST reject with `invalid_request` unless binding is optional and the deployment profile expressly permits an unbound output. A failed proof that authenticates the requester uses `invalid_client` under {{Section 5.2 of RFC6749}}. Other token endpoint failures follow {{ACTOR}}.

# Resource server processing {#txn-token-rs-processing}

The RS validates the Transaction Token under its deployment profile, including the signature, trusted issuer, trust-domain audience, time validity, and any top-level confirmation proof. Reject a delegated token without `iss`. Apply the chain checks and subject-and-actor authorization procedure of {{ACTOR}}. When policy requires `req_wl` to identify the actor, establish that match in the applicable namespaces. The `req_wl` claim cannot replace the actor pair.

Use the deployment's Transaction Token rejection procedure. Treat an invalid token, failed proof, or outermost actor identifying the subject as a validation failure. Treat denial of subject or actor authority as an authorization failure. Return a server error when a temporary failure prevents a decision.

# Discovery

An AS or TTS using the `actor_profile_token_exchange` metadata object defined by {{ACTOR}} can advertise the Transaction Token URI for supported subject and requested token types and the JWT URI for workload actor credentials. Advertising the JWT URI does not identify a particular workload profile or enable a second interpretation of the same credential.

# Security Considerations

A trust-domain audience permits a class of services to receive a Transaction Token. It does not authorize every workload in that domain to exchange it. Rebind may supersede an earlier presenter's binding, so the TTS needs an authenticated requester, an authorized transaction context, and independent authorization of the new actor. The prior actor's appearance in a chain does not demonstrate consent to that exchange.

A deployment using a WPT at a token endpoint specifies how its proof covers the request and how the recipient verifies it. For example, a deployment can carry a WPT in the `Authorization` header with scheme `WPT`, the credential in `Workload-Identity-Token`, and that same credential as `actor_token`. Its profile can require `oth` to cover the submitted subject token in addition to the `wth` binding to the credential.

# Privacy Considerations

The `txn` value links calls within a transaction. The `req_wl` and actor identifiers can reveal internal service relationships. Limit disclosure to the intended trust domain and limit logging as described in {{Section 15 of I-D.ietf-oauth-transaction-tokens}}.

# IANA Considerations

This document requests no IANA actions.

--- back

# Example

A booking tool receives a JWT access token for Alice, bound to her travel assistant's key. It requests a Transaction Token to check inventory. The tool authenticates to the TTS with a WIMSE credential and a WPT. Its credential identifies `wimse://travel.example/booking`. The TTS verifies the proof and the input audience, authorizes the tool for Alice, and maps the requested inventory operation into the authority of the original booking request.

The example shows selected claims. This deployment binds the resulting token to the key in the tool's credential and requires its proof at the inventory service.

~~~json
{
  "iss": "https://tts.travel.example",
  "sub": "alice",
  "aud": "https://travel.example",
  "req_wl": "wimse://travel.example/booking",
  "cnf": { "jkt": "0ZcOCORZNYy9ZhHiZN..." },
  "act": {
    "iss": "wimse://travel.example",
    "sub": "wimse://travel.example/booking",
    "act": { "iss": "https://as.example", "sub": "assistant" }
  }
}
~~~

The inventory service checks Alice's authority and the booking tool's permission to exercise it. The assistant remains in the chain as prior-actor context.
