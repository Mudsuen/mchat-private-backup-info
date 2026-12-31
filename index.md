---
title: Mchat Private Backup
---
# Mchat Private Backup

A personal disaster recovery tool for one Google account. It backs up a searchable chat index from the owner's Mac. It is not a public sign-up service.

The Mac encrypts the index locally. The backup job uploads encrypted archive parts to a private Google Drive folder, checks their integrity and reports failures locally. Photos, videos and other attachments stay on the Mac. The job does not call an AI model.

## Google Drive access

The tool requests the `drive.file` permission to create its backup folder, upload archives and verify files it created or that were explicitly opened with it. It does not need access to the rest of the owner's Drive.

[Privacy policy](./privacy.html)
