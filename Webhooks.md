# Webhooks
## Overseerr
1. In Overseerr go to Settings
2. Then go to Notifications
3. Then select Webhook
4. Enable the agent and add your cli_debrid instance URL and port
5. Click Test and Save at the bottom of the page
<img width="748" alt="overseerr" src="https://github.com/user-attachments/assets/55c78252-ac78-4fcf-8fce-bf5f62e42921" />

## Zurg - Symlinking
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
zurg_mount_base="/mnt/zurg/__all__" # Base path for checking files including __all__, replace with your actual mount location
max_attempts=25       # Total attempts (1 initial + 24 retries or 4 minutes)
initial_delay=1      # Seconds before first check
retry_interval=10     # Seconds between retries

# Notify webhook for each item after verification
for arg in "$@"
do
    # Clean the argument
    # First, strip any parent folder(s) from the argument to get the base filename.
    # The '--' ensures that arguments starting with a hyphen are treated as filenames.
    arg_basename=$(basename -- "$arg")
    # Then, apply the original cleaning step to remove any backslashes.
    arg_clean=$(echo "$arg_basename" | sed 's/\\//g')
    # Construct the full path to check
    full_path="$zurg_mount_base/$arg_clean"

    echo "[$(date '+%Y-%m-%d %H:%M:%S')] Verifying path: $full_path"

    path_valid=false
    attempt=1

    # Initial delay before the first check
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] Initial delay for $initial_delay seconds..."
    /bin/sleep $initial_delay # Using /bin/sleep
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] Initial delay finished."


    while [ $attempt -le $max_attempts ]; do
        echo "[$(date '+%Y-%m-%d %H:%M:%S')] Attempt $attempt/$max_attempts: Checking for '$full_path'"
        # Check if the path exists and is a directory
        if [ -d "$full_path" ]; then
            echo "[$(date '+%Y-%m-%d %H:%M:%S')] Directory found: $full_path"
            # Check if the directory is not empty
            if [ -n "$(find "$full_path" -mindepth 1 -print -quit 2>/dev/null)" ]; then
                echo "[$(date '+%Y-%m-%d %H:%M:%S')] Directory is not empty: $full_path"
                path_valid=true
                break # Exit the verification loop
            else
                echo "[$(date '+%Y-%m-%d %H:%M:%S')] Directory is empty: $full_path"
            fi
        else
            echo "[$(date '+%Y-%m-%d %H:%M:%S')] Path is not a directory or does not exist: $full_path"
        fi

        # If not the last attempt and path is not yet valid, wait before retrying
        if [ "$path_valid" = false ] && [ $attempt -lt $max_attempts ]; then
            echo "[$(date '+%Y-%m-%d %H:%M:%S')] Path not fully verified. Waiting $retry_interval seconds before retry..."
            /bin/sleep $retry_interval # Using /bin/sleep
            echo "[$(date '+%Y-%m-%d %H:%M:%S')] Retry delay finished." # Added log after sleep
        fi

        # Increment attempt counter
        attempt=$((attempt + 1))
    done

    # Proceed only if the path was validated (directory exists and is not empty)
    if [ "$path_valid" = true ]; then
        echo "[$(date '+%Y-%m-%d %H:%M:%S')] Verification successful. Notifying webhook for: $arg_clean"
        /bin/sleep 5 # Final sleep
        # URL-encode the cleaned argument
        encoded_webhook_arg=$(echo -n "$arg_clean" | python3 -c "import sys, urllib.parse as ul; print(ul.quote(sys.stdin.read()))")
        # Call the webhook
        curl -s -X GET "$webhook_url?file=$encoded_webhook_arg"
        echo # Add a newline after curl for better log readability
    else
        echo "[$(date '+%Y-%m-%d %H:%M:%S')] Verification failed for '$full_path' after $max_attempts attempts. Skipping webhook."
    fi
done

echo "[$(date '+%Y-%m-%d %H:%M:%S')] Updates completed!"
```
3. Ensure your Zurg instance can access both the config.yml and cli_update.sh file

## Zurg - Plex Update

> This is used to update Plex directly from Zurg as media items become available locally 
1. In your Zurg config.yml under "on_library_update" add:
```bash
on_library_update: sh ./cli_update.sh "$@"
```
2. Create a new cli_update.sh file. This script will verify the folder's presence in your rclone drive, and the presence of at least one file within. The cli_update.sh file will contain:

```bash
#!/bin/bash

# Configuration
webhook_url="http://localhost:5000/webhook/rclone"  # Replace with your actual webhook URL
zurg_mount_base="/mnt/zurg/__all__" # Base path for checking files including __all__, replace with your actual mount location
max_attempts=25       # Total attempts (1 initial + 24 retries or 4 minutes)
initial_delay=1      # Seconds before first check
retry_interval=10     # Seconds between retries

# Plex Configuration - REPLACE THESE WITH YOUR ACTUAL PLEX DETAILS
plex_url="YOUR_PLEX_URL" # e.g., http://localhost or http://192.168.1.100
plex_port="32400"        # Default Plex port is 32400
plex_token="YOUR_PLEX_TOKEN" # Your Plex access token

# Notify webhook for each item after verification
for arg in "$@"
do
    # Clean the argument
    # First, strip any parent folder(s) from the argument to get the base filename.
    # The '--' ensures that arguments starting with a hyphen are treated as filenames.
    arg_basename=$(basename -- "$arg")
    # Then, apply the original cleaning step to remove any backslashes.
    arg_clean=$(echo "$arg_basename" | sed 's/\\//g')
    # Construct the full path to check
    full_path="$zurg_mount_base/$arg_clean"

    echo "[$(date '+%Y-%m-%d %H:%M:%S')] Verifying path: $full_path"

    path_valid=false
    attempt=1

    # Initial delay before the first check
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] Initial delay for $initial_delay seconds..."
    /bin/sleep $initial_delay # Using /bin/sleep
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] Initial delay finished."


    while [ $attempt -le $max_attempts ]; do
        echo "[$(date '+%Y-%m-%d %H:%M:%S')] Attempt $attempt/$max_attempts: Checking for '$full_path'"
        # Check if the path exists and is a directory
        if [ -d "$full_path" ]; then
            echo "[$(date '+%Y-%m-%d %H:%M:%S')] Directory found: $full_path"
            # Check if the directory is not empty
            if [ -n "$(find "$full_path" -mindepth 1 -print -quit 2>/dev/null)" ]; then
                echo "[$(date '+%Y-%m-%d %H:%M:%S')] Directory is not empty: $full_path"
                path_valid=true
                break # Exit the verification loop
            else
                echo "[$(date '+%Y-%m-%d %H:%M:%S')] Directory is empty: $full_path"
            fi
        else
            echo "[$(date '+%Y-%m-%d %H:%M:%S')] Path is not a directory or does not exist: $full_path"
        fi

        # If not the last attempt and path is not yet valid, wait before retrying
        if [ "$path_valid" = false ] && [ $attempt -lt $max_attempts ]; then
            echo "[$(date '+%Y-%m-%d %H:%M:%S')] Path not fully verified. Waiting $retry_interval seconds before retry..."
            /bin/sleep $retry_interval # Using /bin/sleep
            echo "[$(date '+%Y-%m-%d %H:%M:%S')] Retry delay finished." # Added log after sleep
        fi

        # Increment attempt counter
        attempt=$((attempt + 1))
    done

    # Proceed only if the path was validated (directory exists and is not empty)
    if [ "$path_valid" = true ]; then
        echo "[$(date '+%Y-%m-%d %H:%M:%S')] Verification successful. Notifying webhook for: $arg_clean"
        /bin/sleep 5 # Final sleep
        # URL-encode the cleaned argument
        encoded_webhook_arg=$(echo -n "$arg_clean" | python3 -c "import sys, urllib.parse as ul; print(ul.quote(sys.stdin.read()))")
        
        # Construct the full webhook URL with Plex parameters
        full_webhook_url="$webhook_url?file=$encoded_webhook_arg&plex_url=$plex_url&plex_port=$plex_port&plex_token=$plex_token"
        
        echo "[$(date '+%Y-%m-%d %H:%M:%S')] Calling webhook: $full_webhook_url" # Log the full URL for debugging (consider removing token from log in production)
        # Call the webhook
        curl -s -X GET "$full_webhook_url"
        echo # Add a newline after curl for better log readability
    else
        echo "[$(date '+%Y-%m-%d %H:%M:%S')] Verification failed for '$full_path' after $max_attempts attempts. Skipping webhook."
    fi
done

echo "[$(date '+%Y-%m-%d %H:%M:%S')] Updates completed!"
```

3. Ensure your Zurg instance can access both the config.yml and cli_update.sh file