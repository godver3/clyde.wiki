# Webhooks
## Overseerr
1. In Overseerr go to Settings
2. Then go to Notifications
3. Then select Webhook
4. Enable the agent and add your cli_debrid instance URL and port
5. Click Test and Save at the bottom of the page
<img width="748" alt="overseerr" src="https://github.com/user-attachments/assets/55c78252-ac78-4fcf-8fce-bf5f62e42921" />

## Zurg
> This is used specifically for Symlinking when adding items outside of cli_debrid to allow it to pick them up and create Symlinks (i.e. via DMM)
1. In your Zurg config.yml under "on_library_update" add:
```bash
on_library_update: sh ./cli_update.sh "$@"
```
2. Create a new cli_update.sh file. This script will verify the folder's presence in your rclone drive, and the presence of at least one file within. The cli_update.sh file will contain:
```bash
#!/bin/bash

# Configuration
webhook_url="http://localhost:5000/webhook/rclone"  # Replace with your actual webhook URL
zurg_mount_base="/mnt/zurg" # Replace with your rclone base path
max_attempts=6       # Total attempts (1 initial + 5 retries) - adjust as needed
initial_delay=1      # Seconds before first check
retry_interval=5     # Seconds between retries

# Notify webhook for each item after verification
for arg in "$@"
do
    # Clean the argument
    arg_clean=$(echo "$arg" | sed 's/\\//g')
    # Construct the full path to check
    full_path="$zurg_mount_base/$arg_clean"

    echo "Verifying path: $full_path"

    path_valid=false
    attempt=1

    # Initial delay before the first check
    sleep $initial_delay

    while [ $attempt -le $max_attempts ]; do
        echo "Attempt $attempt/$max_attempts: Checking for '$full_path'"
        # Check if the path exists and is a directory
        if [ -d "$full_path" ]; then
            echo "Directory found: $full_path"
            # Check if the directory is not empty
            if [ -n "$(find "$full_path" -mindepth 1 -print -quit)" ]; then
                echo "Directory is not empty: $full_path"
                path_valid=true
                break # Exit the verification loop
            else
                echo "Directory is empty: $full_path"
                # If the directory is empty, we'll treat it as "not found" for retrying
                # Or, you might want to handle this case differently (e.g., skip webhook but don't retry)
                # For now, it will fall through to the retry logic
            fi
        else
            echo "Path is not a directory or does not exist: $full_path"
        fi

        # If not the last attempt and path is not yet valid, wait before retrying
        if [ $attempt -lt $max_attempts ]; then
            echo "Path not fully verified. Waiting $retry_interval seconds before retry..."
            sleep $retry_interval
        fi

        # Increment attempt counter
        attempt=$((attempt + 1))
    done

    # Proceed only if the path was validated (directory exists and is not empty)
    if [ "$path_valid" = true ]; then
        echo "Verification successful. Notifying webhook for: $arg_clean"
        # URL-encode the cleaned argument
        encoded_webhook_arg=$(echo -n "$arg_clean" | python3 -c "import sys, urllib.parse as ul; print(ul.quote(sys.stdin.read()))")
        # Call the webhook
        curl -s -X GET "$webhook_url?file=$encoded_webhook_arg"
    else
        echo "Verification failed for '$full_path' after $max_attempts attempts. Skipping webhook."
    fi
    # Add a small gap between processing arguments if needed
    # sleep 1
done

echo "Updates completed!"
```
3. Ensure your Zurg instance can access both the config.yml and cli_update.sh file
