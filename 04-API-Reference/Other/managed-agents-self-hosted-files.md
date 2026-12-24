---
title: "Files API for self-hosted Claude Managed Agents - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/managed-agents/self-hosted/files"
category: "04-API-Reference/Other"
fetched_at: "2026-12-24T06:24:04Z"
tags: ["agents", "api"]
---

2.  [Managed Agents](managed-agents-overview.md)
3.  [Self-hosted Managed Agents](managed-agents-self-hosted.md)

# Files API for self-hosted Claude Managed Agents

Give your server a file store so that clients can give files to an agent and download the files that it writes.



To request access to self-hosted Claude Managed Agents, contact your Anthropic account team. If you belong to a Claude Console organization that already has access, [sign in to the Claude Console](platform-claude-com-playground.md) and switch to that organization. Then reload this page.

The Files API lets your clients upload an image or a document once and show it to an agent in any message by its ID. On a self-hosted Claude Managed Agents server, the Files API is in preview, and it’s off until you provide a file store. That’s a bucket or, for servers on one host, a directory.

## When to use the Files API

Use the Files API when you:

- Have images or documents that you want an agent to read
- Want an agent to work on files in its sandbox and return the results
- Want to reuse a file across messages or sessions without uploading it again

## What works on your server

Clients can upload files, list them, read their metadata, and delete them, but they can’t download an upload. When a message uses a file in an `image` or `document` block, your server includes the file in the session’s model requests.

Your server can also copy files in and out of sandboxes:

- **Files in:** A file that you attach as a session resource appears under `/mnt/session/uploads`, where it’s read-only.
- **Files out:** Clients can [download the files](#download-outputs) that an agent writes under `/mnt/session/outputs`. Your server tells the agent about that directory.

On Docker Compose, copying starts when you turn on the Files API. On Kubernetes, you also [turn on copying](#copy-on-kubernetes). Workers that you start yourself need another way to [move data in and out](managed-agents-self-hosted-sandbox-files.md#move-data).

## Turn on the Files API

The file store holds each file’s contents. A database backup doesn’t include them, and your server doesn’t encrypt them. Back up and encrypt the store yourself.

Give only this deployment access to the store. A server that runs on a copy of your database, such as for staging, can delete your files.

KubernetesKubernetes

Docker ComposeDocker Compose

Kubernetes

To store files in a bucket, follow these steps:

1.  Create a private bucket that holds nothing else. Don’t give it rules that delete, archive, or lock objects. On AWS, create it in the same account as your server’s identity.

2.  Give your server’s [workload identity](managed-agents-self-hosted-inference-provider.md#give-the-server-a-cloud-credential) the following access to the bucket:

    - **Amazon S3:** Permission to get, put, delete, and list objects, and to abort multipart uploads
    - **Google Cloud Storage:** The Storage Object User role
    - **Azure Blob Storage:** The Storage Blob Data Contributor role

3.  In the `server` block of your server values file, name the store and add 1 GiB of memory. This example uses Azure Blob Storage and starts from the chart’s default memory:

    ``` shiki
    server:
      resources:
        requests: {memory: 2560Mi}
        limits: {memory: 7Gi}
      config:
        files:
          store:
            backend: azure
            azure: {account: acmecmafiles, container: files}
    ```

    

    For another cloud, replace the value of `store`:

    - **Amazon S3:** `{backend: s3, s3: {bucket: <bucket>, region: <region>}}`
    - **Google Cloud Storage:** `{backend: gcs, gcs: {bucket: <bucket>}}`

4.  [Apply the change](managed-agents-self-hosted-configuration-reference.md#apply-a-change-to-the-settings-file).

5.  Print the result of the store test that each server runs when it starts:

    ``` shiki
    kubectl -n cma-server logs -l anthropic.com/role=server --tail=-1 | grep 'file store'
    ```

    

Docker Compose

Set up the terminal where you run Compose commands:

- Run `unset ANTHROPIC_BASE_URL ANTHROPIC_API_KEY ANTHROPIC_AUTH_TOKEN`. Otherwise, Compose passes their values to your server, which uses them for model calls.
- If your stack uses extra Compose files, list every file in `COMPOSE_FILE`, including `docker-compose.yml` and any `docker-compose.override.yml`. For example, run `export COMPOSE_FILE=docker-compose.yml:docker-compose.egress.yml`.
- If your stack has a custom project name, export it as `COMPOSE_PROJECT_NAME`.

To store files in the stack’s `files` volume, follow these steps:

1.  Check that the host has 1 GiB of memory to spare.

2.  Add this setting to `compose.config.yaml`:

    ``` shiki
    files:
      store: {backend: directory, directory: {path: /srv/files}}
    ```

    

3.  Stop your clients. From a separate terminal, check that no session is `running`. Then, wait 1 minute longer than `CMA_SANDBOX_MAX_IDLE` so that idle sandboxes save their memory store files. If you haven’t set that variable, wait 2 minutes.

4.  In your Compose terminal, restart the server and the sandbox service:

    ``` shiki
    docker compose stop sandbox
    docker compose up -d --force-recreate cma-server sandbox
    ```

    

5.  Print the result of the store test that your server runs when it starts:

    ``` shiki
    docker compose logs cma-server | grep 'file store'
    ```

    

6.  Check that `docker compose logs sandbox` shows `sessions get their files under /mnt/session`.

After both checks pass, start your clients again. Repeat steps 3–6 whenever you change `files.store`. Running `docker compose down -v` deletes the `files` volume and every file in it.

If the store is ready, the log says `the file store works: the server wrote, read and deleted an object`. If it says `the file store failed its check`, that line’s `error` field gives the cause. If neither line appears, [read the logs](managed-agents-self-hosted-troubleshooting.md#read-the-logs) to check that your server started.

## Turn on copying on Kubernetes

If your sandboxes run on Kubernetes, each sandbox pod needs an extra container to copy files in and out. The container adds 0.5 CPU and 128 MiB of memory to the pod’s limits.



Before you turn on copying, build every sandbox image, including your own, with the scripts and `ant` version in your release’s archive. With an earlier image, new sandbox pods can’t run any session.

To add the container, follow these steps in the top directory of the archive for the release that you’re running:

1.  1

    ### Set the build variables

    Set `$REGISTRY`, `$TAG`, and `$PLATFORM` as you did to [build the other images](managed-agents-self-hosted-kubernetes.md#build-and-push-the-images).

2.  2

    ### Build the image

    Build and push the container’s image:

    ``` shiki
    docker buildx build --platform "$PLATFORM" -f kubernetes/filesync/Dockerfile -t "$REGISTRY/cma-filesync:$TAG" --push .
    ```

    

3.  3

    ### Turn on copying in the values file

    In each environment’s sandbox values file, set `sandbox.files.enabled` to `true`. Set `sandbox.workspace.size` high enough to hold a session’s attached files, outputs, and working directory.

4.  4

    ### Upgrade the sandbox chart

    For each environment, run this command with its Helm release name, namespace, values files, and any `--set` options:

    ``` shiki
    helm upgrade cma kubernetes/chart --namespace cma -f cma-values.yaml --wait
    ```

    

Sessions that already have a sandbox don’t get copying, so start a new session to use it. At each upgrade, build the image again from the new archive, because sandbox pods can’t start without it.

## Upload a file

Clients [upload files](managed-agents-files.md#uploading-files) as they do on the hosted service and add the `self-hosted-files-2026-12-09` beta. Your server returns a `400` error if a request uploads, lists, reads, downloads, or uses a file without that beta.

Send the beta only to your server, because the hosted service refuses it. How you send it depends on the client:

- **cURL:** Add it to the `anthropic-beta` header.
- **The SDK:** Pass it with each call instead of setting it once on the client. Session calls add the Managed Agents beta for you.
- **The `ant` CLI:** Pass it with `--beta`. On session commands, also pass `--beta managed-agents-2026-04-01`.

## Download an agent’s files



File events such as `session.files_synced` are in preview and subject to change. They require the `self-hosted-files-2026-12-09` beta in the `anthropic-beta` header.

A session can go idle before your server has stored its outputs, and deleting a session deletes them. To download them all, [point your client at your server](managed-agents-self-hosted-call-the-api.md#point-your-client-at-your-server) and follow these steps after the agent’s turn ends:

1.  1

    ### Wait for the outputs to sync

    Your server sends a `session.files_synced` event when it finishes copying a turn’s outputs. Repeat this request until it returns that event instead of the last tool result. Set a time limit, such as 5 minutes, because the event doesn’t arrive if the turn changed no outputs.

    cURL
    CLI
    Python
    TypeScript
    C#
    Go
    Java
    PHP
    Ruby
    Rust

    LanguagePython

    Python
    

    ``` shiki
    client = Anthropic()
    session_id = os.environ["SESSION_ID"]
    betas = ["managed-agents-2026-04-01", "self-hosted-files-2026-12-09"]
    # The SDK has no type for session.files_synced
    event_types: list = ["user.tool_result", "session.files_synced"]

    # Check every 5 seconds for up to 5 minutes
    for _ in range(60):
        events = client.beta.sessions.events.list(
            session_id, types=event_types, order="desc", limit=1, betas=betas
        )
        if events.data and events.data[0].type == "session.files_synced":
            print("Files synced")
            break
        time.sleep(5)
    ```

2.  2

    ### Check for errors

    [List the session’s events](managed-agents-events-and-streaming.md#list-past-events) with the same two betas and the type `session.error`. These events report any outputs that your server couldn’t store.

3.  3

    ### List and download the files

    The list also includes your own uploads, which you can’t download. File names can repeat, so save each output under its ID:

    cURL
    CLI
    Python
    TypeScript
    C#
    Go
    Java
    PHP
    Ruby
    Rust

    LanguagePython

    Python
    

    ``` shiki
    client = Anthropic()
    session_id = os.environ["SESSION_ID"]
    betas = ["managed-agents-2026-04-01", "self-hosted-files-2026-12-09"]

    for file in client.beta.files.list(scope_id=session_id, betas=betas):
        if file.downloadable:
            with client.beta.files.with_streaming_response.download(
                file.id, betas=betas
            ) as content:
                content.stream_to_file(file.id)
            print(f"Saved {file.filename} as {file.id}")
    ```

If the wait reached its time limit, your server might still be copying outputs. Check that you have every file before you delete the session.

## Considerations

- **If you use a bucket on Docker Compose, it needs its own credential:** [Pass the server a credential](managed-agents-self-hosted-configuration-reference.md#pass-a-credential-to-the-compose-stack) instead of using the host’s cloud role. Code in a session could take that role and reach every file.
- **Access depends on the role:** Administrators and the server API key reach every file. People with the `developer` or `user` role reach only their own uploads and the files of sessions that they can read. If you use [your own authorization service](managed-agents-self-hosted-upgrade-special-cases.md#authorization-service), it needs rules for the `file:` actions, such as `file:get` and `file:attach`.
- **Files stay in their first store:** If you change stores, keep the earlier one. Your server can still read an earlier bucket that it has access to. Files in an earlier directory return a `500` error until you change back.
- **Proxies must allow large, slow uploads:** For `POST /v1/files`, allow 500 MB bodies and 50-minute requests. Turn off buffering and set an idle timeout longer than 10 minutes.

## Next steps



[Call the API on a self-hosted server](managed-agents-self-hosted-call-the-api.md)

Start a session and send it a message.

[PreviousDynamic workflows](managed-agents-self-hosted-dynamic-workflows.md)[NextConfiguration reference](managed-agents-self-hosted-configuration-reference.md)
