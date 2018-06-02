Welcome to the wiki wiki!

We now use Casey Watt's version of CASAuth for logging in using CCID:

    https://github.com/caseywatts/CASAuth

The only non-obvious configuration is the naming:
```
# If you dont like the uid that CAS returns (ie. it returns a number) you can
# modify the routine below to return a customized username instead.
#
# Default: Returns the username, untouched
function casNameLookup($username) {
  $attr = phpCAS::getAttributes();
  return 'CCID-' . $attr['global'];
}

# If your users aren't all on the same email domain you can
# modify the routine below to return their email address
#
# Default: Returns $username@EmailDomain
function casEmailLookup($username) {
  phpCAS::getUser();
}
```
