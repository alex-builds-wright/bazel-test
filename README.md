# Bazel Git Proxy Repro for Claude Code Web

This minimal Bazel project reproduces the git proxy issue in Claude Code Web.

## Issue Summary

Claude Code Web uses a secure git proxy that sets `HTTP_PROXY` and `HTTPS_PROXY` 
environment variables with JWT token authentication. Bazel may not properly respect 
these standard proxy environment variables when making git requests to fetch 
dependencies from the Bazel Central Registry (BCR).

## Reproduction Steps

1. Open this repository in Claude Code Web (https://claude.ai/code)
2. Run any of these commands:
   ```bash
   bazel build //src:hello
   ```
   or
   ```bash
   bazel fetch //...
   ```

3. Observe the error when Bazel tries to fetch `rules_cc` from BCR

## Expected Behavior

Bazel should use the proxy settings to fetch dependencies.

## Actual Behavior

Bazel fails to authenticate through the git proxy (JWT token issue).

## Comparison Test

To verify the proxy works for regular git:
```bash
git clone https://github.com/bazelbuild/rules_cc.git /tmp/test-clone
```

If git clone works but bazel fetch fails, this confirms the issue is Bazel-specific 
proxy handling.

## Environment Info

Check proxy settings:
```bash
echo "HTTP_PROXY: $HTTP_PROXY"
echo "HTTPS_PROXY: $HTTPS_PROXY"
```

## Related

- Similar issue was found with Yarn in October 2025, which required `YARN_HTTP_PROXY` 
  and `YARN_HTTPS_PROXY` variables instead of standard proxy env vars.
