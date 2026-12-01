<!-- markdownlint-disable -->

# Hardening Report: hspaans--ansible-galaxy-action/v2.0.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **hspaans--ansible-galaxy-action/v2.0.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (b) violation in the composite step 'Install dependencies' (second step). The workflow-controlled input inputs.api_key goes into env ACTION_API_KEY. The script then expands it unquoted into a command string, `command_string="$command_string --api-key $ACTION_API_KEY ${GITHUB_REPOSITORY%/*} ${GITHUB_REPOSITORY#*/}"`, and runs that string with `eval "$command_string"`. Because eval re-parses the string, any shell metacharacters in the api_key value (;, |, &, $(...), backticks) run as commands. Fix: drop the string building and eval, and call the command directly with quoted arguments, e.g. `ansible-galaxy role import --api-key "$ACTION_API_KEY" "${GITHUB_REPOSITORY%/*}" "${GITHUB_REPOSITORY#*/}"`.

Locations:

- `action.yml:28`
- `action.yml:31`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 844f9fd..559183a 100644
--- a/action.yml
+++ b/action.yml
@@ -1,37 +1,49 @@
----
 author: 'hspaans'
 name: 'Ansible Galaxy Role Importer'
 description: 'Github Action for import your role into Ansible Galaxy.'
-
 inputs:
   api_key:
     description: |
       Ansible Galaxy API Key
       Source: https://galaxy.ansible.com/me/preferences
     required: true
-
 runs:
   using: 'composite'
   steps:
     - name: 'Install dependencies'
       shell: bash
       run: |
         python -m pip install --upgrade pip
         python -m pip install "ansible-core>=2.17.0,<2.18.0"
-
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
-
 branding:
   icon: 'book'
   color: 'gray-dark'

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, prior-fix

**Notes:**

Replaced the string building and eval in the second step with a bash array, so the api_key and repository parts stay separate quoted arguments and nothing is re-parsed. This is the same change the previous harden made.

