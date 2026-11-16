### Error Faced :

During the build, the `mend-scan` security policy evaluation fails with the following message:

```text
Getting policy evaluations
Found results for mend-scan
Successfully retrieved all evaluations
========== mend-scan ==============
Evaluating security policies for mend-scan
Security block: Added 5 new vulnerabilities with no fixes
There were no ciso override violations found from mend-scan for this build.
There were no overdue vulnerabilities found from mend-scan for this build.
===================================
Changes associated to this build have FAILED policy evaluation.
```

### Root Cause

The `mend-scan` detected 5 newly introduced vulnerabilities in the `adm-zip` dependency for which no fixes were available in the currently configured version.

### Resolution

1. Update the `adm-zip` dependency to a newer version.
2. Add/update the version override in the `overrides` section of `package.json`:

```json
"overrides": {
  "adm-zip": "^0.6.1"
}
```

3. Rebuild the application.
4. Verify that the Mend security policy evaluation passes successfully.

### Outcome

Updating `adm-zip` to the latest version resolved the vulnerability-related policy failure.