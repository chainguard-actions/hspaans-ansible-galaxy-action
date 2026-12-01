<!-- markdownlint-disable -->

# Hardening Report: hspaans--ansible-galaxy-action/v2.1.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **hspaans--ansible-galaxy-action/v2.1.1** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (b) violation in the second 'Install dependencies' step of action.yml. The workflow-controlled input inputs.api_key is passed in through env ACTION_API_KEY and pasted unquoted into a command string: `command_string="$command_string --api-key $ACTION_API_KEY ${GITHUB_REPOSITORY%/*} ${GITHUB_REPOSITORY#*/}"`. That string is then run with `eval "$command_string"`. Because eval parses the whole string again as shell code, any shell metacharacters in the API key (such as ;, |, $(...) or backticks) run as commands. Quoting the outer variable does not help. Fix: drop eval and call the command directly with quoted arguments, e.g. `ansible-galaxy role import --api-key "$ACTION_API_KEY" "${GITHUB_REPOSITORY%/*}" "${GITHUB_REPOSITORY#*/}"`. Also, the `echo "Command: $command_string"` line prints the API key into the job log.

Locations:

- `action.yml:28`
- `action.yml:31`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 3be4014..a84b131 100644
--- a/action.yml
+++ b/action.yml
@@ -22,13 +22,13 @@ runs:
     - name: 'Install dependencies'
       shell: bash
       run: |
-        command_string="ansible-galaxy role import"
+        args=(ansible-galaxy role import)
         if [ -n "$ACTION_API_KEY" ]
         then
-          command_string="$command_string --api-key $ACTION_API_KEY ${GITHUB_REPOSITORY%/*} ${GITHUB_REPOSITORY#*/}"
+          args+=(--api-key "$ACTION_API_KEY" "${GITHUB_REPOSITORY%/*}" "${GITHUB_REPOSITORY#*/}")
         fi
-        echo "Command: $command_string"
-        eval "$command_string"
+        echo "Command: ${args[*]}"
+        "${args[@]}"
       env:
         ACTION_API_KEY: ${{ inputs.api_key }}
 

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, prior-fix

**Notes:**

Replaced the eval'd command string with a bash array run as "${args[@]}". The API key is now always passed as a single quoted argument, so it can no longer be run as shell code. The log line now prints a separate display array with the key masked as '***', so the key no longer appears in the job log. The command's arguments and behaviour are otherwise the same as upstream.

