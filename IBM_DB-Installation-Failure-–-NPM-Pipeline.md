### Error Faced :

During the CIO CICD NPM Wrapper execution, `npm ci` fails while installing the `ibm_db` package.

**Initial error from pipeline logs:**

```text
npm error code 1
npm error path /workspace/cloned-git-repository/node_modules/ibm_db
npm error command failed
npm error command sh -c node installer/driverInstall.js

npm error INFO: platform = linux, arch = x64, node.js version = v22.23.2
npm error Unable to find 'make' in PATH. Installation may fail!
```

The pipeline also displayed incomplete logs, making it difficult to identify the actual installation issue.

### Troubleshooting and Changes

**Step 1: Enable complete NPM logs**

Updated `.npmrc` with the following configuration:

```ini
ignore-scripts=false
loglevel=warn
```

After this change, complete logs were available in the pipeline.

**Step 2: Update the IBM_DB package version**

Based on the installation logs, the `ibm_db` dependency version was updated by BOB in `package.json`:

```json
"ibm_db": "^4.1.0"
```

### Subsequent Pod Errors

After updating the package version, the CLBO pod logs showed a different error.

**Previous error:**

```text
Error: Could not locate the bindings file.

Tried:
 /app/node_modules/ibm_db/build/odbc_bindings.node
 /app/node_modules/ibm_db/build/Release/odbc_bindings.node
 /app/node_modules/ibm_db/compiled/22.23.2/linux/x64/odbc_bindings.node

Node.js v22.23.2
```

**New error after the package version update:**

```text
Error: libcrypt.so.1: cannot open shared object file:
No such file or directory

code: 'ERR_DLOPEN_FAILED'

Node.js v22.23.2
```
