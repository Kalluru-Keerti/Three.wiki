### Error Faced :

During the `deploy-to-test` validation, deployment to the `dal-containers` region fails.

**Exact error from error.log:**

```text
Failed to deploy registry.cirrus.ibm.com/intrakeer/cirrus-pp-poc:1.0.0-r69a24a4

Waiting for deployment "iacs-poc-test-poc" rollout to finish: 1 old replicas are pending termination...

error: deployment "iacs-poc-test-poc" exceeded its progress deadline

Inspect the ReplicaSet, Pods, and Events to debug any potential deployment errors
```

**Deployment summary:**

```text
REGION          STATUS
------          ------
dal-containers  Failed
```

### Root Cause

The application deployment was unable to complete successfully because the required `ibm_db` driver installation step was missing from the package build configuration.

### Resolution

Add the following build script to the `scripts` section in `package.json`:

```json
"scripts": {
  "build": "node node_modules/ibm_db/installer/driverInstall.js"
}
```

### Outcome

Adding the `ibm_db` driver installation command to `package.json` resolved the deployment issue. 