# exec_all

Run one command inside a container across **every** Kubernetes pod whose name matches a substring.

`kubectl exec` targets a single pod at a time. When a Deployment or StatefulSet is scaled to a dozen
replicas, checking a config file or tailing a log means running the same command a dozen times.
`exec_all` does it in one line:

```bash
./exec_all.sh 'cat /etc/app/config.yaml' api-container api-server
```

Two equivalent scripts are provided — `exec_all.sh` for bash/zsh and `exec_all.PS1` for PowerShell.

## Requirements

- `kubectl`, on your `PATH` and already pointed at the right cluster and namespace
  (`kubectl config current-context` / `kubectl config set-context --current --namespace=<ns>`)
- Permission to run `pods/exec` in that namespace
- `/bin/bash` inside the target container — the scripts invoke `/bin/bash -c`, so images built on
  Alpine or `scratch` will not work without editing the shell path

## Usage

```
./exec_all.sh   '<command>' '<container_name>' '<pod_name_substring>'
.\exec_all.PS1  '<command>' '<container_name>' '<pod_name_substring>'
```

| Argument | Description |
| --- | --- |
| `command` | Shell command to run inside the container. Quote it, so your local shell doesn't expand it first. |
| `container_name` | Container to target within each pod (passed to `kubectl exec -c`). |
| `pod_name_substring` | Plain substring filter against pod names in the current namespace. |

The scripts list pods in the current namespace, keep the ones whose name contains
`pod_name_substring`, and run `command` in `container_name` in each of them, one after another.
Output from each pod is streamed to your terminal as it runs.

On first use, make the bash script executable:

```bash
chmod +x exec_all.sh
```

## Examples

Check the running app version on every `payments-` pod:

```bash
./exec_all.sh 'cat /app/VERSION' app payments-
```

Look for errors in a log file across all workers:

```bash
./exec_all.sh 'grep -c ERROR /var/log/app.log' worker worker-
```

Confirm an environment variable is set everywhere after a rollout:

```bash
./exec_all.sh 'echo $DATABASE_HOST' api api-
```

Same thing from PowerShell:

```powershell
.\exec_all.PS1 'cat /app/VERSION' app payments-
```

## Notes and caveats

- **Dry run first.** The substring is matched literally against every pod name in the namespace, so
  a short filter can match more than you intend. Preview the target list with:
  ```bash
  kubectl get pods --no-headers -o custom-columns=":metadata.name" | grep <substring>
  ```
- **Anything you pass gets executed.** These scripts are a loop around `kubectl exec` and offer no
  confirmation prompt. Treat destructive commands (`rm`, `kill`, service restarts) accordingly.
- **Sequential, not parallel.** Pods are processed one at a time; a hanging command on one pod
  blocks the rest. Use `timeout` inside the command if that's a concern.
- **A failing pod doesn't stop the loop.** If `kubectl exec` fails on one pod, the script prints the
  error and continues to the next.
- **Namespaces.** There is no namespace flag; switch namespaces with
  `kubectl config set-context --current --namespace=<ns>` before running.

## How it works

Both scripts do the same three steps:

1. `kubectl get pods --no-headers -o custom-columns=":metadata.name"` to get bare pod names.
2. Filter that list by substring (`grep` in bash, `Select-String` in PowerShell), writing the
   matches to a temporary file.
3. Loop over the file and run `kubectl exec -c "<container>" --stdin --tty "<pod>" -- /bin/bash -c "<command>"`
   for each match, then delete the temporary file.

The bash version uses `/tmp/temp_pod_name`; the PowerShell version writes `temp_pods_name.txt` in
the current directory. Both are removed when the script finishes.
