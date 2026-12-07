# Linux Troubleshooting: Permission Denied Error

## 1. Issue Description
A user reported that the `start-demo.sh` script was not working. Running the script returned a "Permission denied" error, even after downloading a fresh copy.

## 2. Environment
- Operating System: Linux
- File: `start-demo.sh`
- Issue: Script execution failure

## 3. Root Cause
The script did not have the required execute permission.

## 4. Troubleshooting and Corrective Action
Used the following Linux command to grant execute permission:

```bash
chmod +x start-demo.sh
```

This updated the file permissions, allowing the script to execute.

## 5. Verification
Executed the script again and confirmed that the demo environment started successfully.

## 6. Requester Feedback
Omar confirmed that the script was working and the issue had been resolved.

## 7. Skills Demonstrated
- Linux command-line operations
- File permission management
- Bash script troubleshooting
- Technical problem-solving
- IT support documentation
