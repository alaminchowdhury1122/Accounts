PROJECT NOTES

What I am trying to make:
    A web page from where I can go to any of my emails or any of my drives,
    all in one place. Emails in one column, drives in another column.
    My accounts: university edu mail, Proton Mail, Gmail, several Google
    Drives (one per account), Proton Drive, Mega and Terabox. I use Brave.

  What I first asked for:
    Something like a file manager, where I can see all my mails and drives
    together, like partitions in the Linux file manager.

  What Claude explained:
    A normal web page cannot log in to Proton, Mega or Terabox and read my
    files. So this page is a launcher: each row opens that service in a new tab.
    For real file access on Kubuntu: rclone mounts drives as folders in Dolphin,
    and Thunderbird can show many mail accounts in one window. RcloneView is a
    GUI for rclone, but its RAM needs felt too much for me, so I will explore
    that part on my own.

  What I did not like in version 1:
    It looked too normal.

  What I want in this version:
    1. Every row has Edit and Delete.
    2. Press and drag a row to move it up or down (same for drives).
    3. Add any link or any email, like a pinned tab in Brave or Chrome.
    4. A more special look.
    5. Changes are saved in this browser (localStorage), so they stay after
       I close the page. They do not sync to other browsers or devices.

  Ideas for later:
    Export and import my list as a file, groups or folders, search box.
