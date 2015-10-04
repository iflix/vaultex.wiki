The namespace for `auth` related things is `vaultex.auth`.

# Top Level APIs

## listBackends(callback)

Lists enabled auth backends

## enableBackend(mountPoint, options, callback)

Enables a backend mounted at `mountPoint`

`options`:

Name|Default|Required|Description
----|-------|--------|-----------
type|n/a|✓|The type of auth backend you wish to enable
description|n/a||A description for the mounted backend

## disableBackend(mountPoint, callback)

Disables the backend mounted at `mountPoint`

## listPolicies(callback)

Lists all Vault policies

## getRules(name, callback)

Fetches rules for policy `name`.

## addPolicy(name, rules, callback)

Creates a new policy `name` with `rules`.

## updatePolicy(name, rules, callback)

*Symlinked to `addPolicy`*

## deletePolicy(name, callback)

Deletes the policy `name`

## Backends

All backend APIs support passing a custom `mountPoint` as the last parameter. `mountPoint` defaults to `auth` if not specified.

## auth.appID
### appID(appId, userId, callback)

Log in using `appID` authentication backend.

## auth.github

### github.login(token, callback)

Log in using `github` authentication backend.

`token` should be your github personal access token.

### github.setOrganisation(organisation, callback)

Sets the organisation to `organisation` for this github backend.

### github.mapTeam(team, role, callback)

Maps team `team` to role `role` for this backend.

## auth.ldap
### ldap(username, password, callback)

Log in using `ldap` method. 

## auth.token
### token.create(options, callback)

For a list of options, see [Vault Documentation](https://www.vaultproject.io/docs/auth/token.html)

### token.lookup(token, callback)

Returns info for `token`.

### token.lookupSelf(callback)

Returns info for the token used to make the request.

### token.revoke(token, callback)

Invalidates `token`.

### token.revokeSelf(callback)

Invalidates token used to make the request.

### token.revokeOrphan(token, callback)

Revokes orphan token `token`.

### token.revokePrefix(path, callback)

Revokes all tokens along the given prefix `path`.

### token.renew(token, options, callback)

Renews token `token`.

`options`:

Name|Default|Required|Description
----|-------|--------|-----------
increment|n/a||Lease increment you request, may be ignored.

## auth.userpass
### userpass(username, password, callback)

Log in using `userpass` method.
