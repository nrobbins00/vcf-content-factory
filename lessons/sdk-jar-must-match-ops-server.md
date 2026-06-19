# SDK JAR must come from the ops server — validate before every build

**Context.** Build 4 of the Avi Load Balancer adapter was compiled against
`vrops-adapters-sdk.jar` extracted from a downloaded NSXAdvancedLBAdapter pak
(`MPforNSXAdvancedLB`). That JAR was a different version from the one on the
target VCF Ops server. The resulting `.pak` installed without error but the
adapter's behavior reflected the older SDK contract, not the server's. The
mistake is silent — javac never complains, the pak installs, and divergence
only surfaces at runtime.

## The rule

**Source the SDK JAR from the live VCF Ops server every time. Validate the
version matches before building.**

Do not reuse a JAR from:
- A previously downloaded third-party pak (`.pak` archive or extracted tree)
- `user/plugins/inbound/*/lib/` on the ops server (tenant-installed paks)
- A cached copy from a prior session

## Procedure

```bash
# 1. SCP the JAR from the ops server (root credentials required)
sshpass -p '<root_pw>' scp \
  root@<ops_host>:/usr/lib/vmware-vcops/tomcat-enterprise/webapps/suite-api/WEB-INF/lib/vrops-adapters-sdk-1.0.jar \
  /tmp/vrops-adapters-sdk.jar

# 2. Record what you got (size + shasum — compare to any prior build)
ls -lh /tmp/vrops-adapters-sdk.jar
shasum -a 256 /tmp/vrops-adapters-sdk.jar

# 3. Build against it
VCFCF_SDK_JAR=/tmp/vrops-adapters-sdk.jar \
  python3 -m vcfops_managementpacks build-sdk content/sdk-adapters/<name>
```

Server canonical path:

```
/usr/lib/vmware-vcops/tomcat-enterprise/webapps/suite-api/WEB-INF/lib/vrops-adapters-sdk-1.0.jar
```

## Why the version matters

The SDK JAR defines the `com.integrien.alive.common.adapter3.*` and
`com.vcfcf.adapter.*` contracts that the adapter compiles against. If the
compiled bytecode references API shapes not present in the server's runtime
class path, the adapter may load with no error but fail silently at the first
call site that hits a missing or renamed method. VCF Ops does not surface these
as install-time failures.

The server's own copy of `vrops-adapters-sdk-1.0.jar` is always the correct
version for the running server — it *is* the runtime. Any other copy is
conjecture.

## Validation step

After SCP, check the JAR size and hash against whatever was used for the prior
build (captured above). A size change is a version change; rebuild is mandatory.
A matching hash on a re-SCP confirms the server hasn't been patched between
builds — safe to reuse `/tmp/vrops-adapters-sdk.jar` for that session only.

Do not cache the JAR across sessions. `/tmp/` is a scratch path; treat every
new build session as requiring a fresh SCP and fresh hash check.

## Live consequence

Avi LB adapter build 4 had this problem. Every `collectBatchMetrics` call
silently returned null metrics because the per-entity analytics response format
(added in the correct SDK version) was not honoured. Objects showed zero
adapter-specific metrics. Build 5 (ops-server JAR + per-entity POST fix)
resolved both issues simultaneously. The JAR mismatch made it impossible to
isolate the root cause cleanly — the SDK version difference was a confounding
variable for the entire session.
