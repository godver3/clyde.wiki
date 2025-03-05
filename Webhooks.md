# Webhooks
## Overseerr
1. In Overseerr go to Settings
2. Then go to Notifications
3. Then select Webhook
4. Enable the agent and add your cli_debrid instance URL and port
5. Click Test and Save at the bottom of the page
<img width="748" alt="overseerr" src="https://github.com/user-attachments/assets/55c78252-ac78-4fcf-8fce-bf5f62e42921" />

## Zurg
> This is used specifically for Symlinking so that Zurg can tell cli_debrid immediately when a file has been placed in the rclone mount
1. In your Zurg config.yml under "on_library_update" add:
```bash
on_library_update: sh ./cli_update.sh "$@"
```
2. Create a new cli_update.sh file that contains:
```bash
#!/bin/bash

# Configuration
webhook_url="http://CLI_DEBRID_URL:PORT/webhook/rclone"  # Replace with your actual webhook URL

# First notify our webhook for each file
for arg in "$@"
do
    arg_clean=$(echo "$arg" | sed 's/\\//g')
    echo "Notifying webhook for: $arg_clean"
    encoded_webhook_arg=$(echo -n "$arg_clean" | python3 -c "import sys, urllib.parse as ul; print(ul.quote(sys.stdin.read()))")
    curl -s -X GET "$webhook_url?file=$encoded_webhook_arg"
done

echo "Updates completed!"
```
3. Ensure your Zurg instance can access both the config.yml and cli_update.sh file
