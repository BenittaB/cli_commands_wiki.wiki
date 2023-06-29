# Introduction
The **chown** command allows you to change the ownership of files and directories. This is another important tool for securing file and directory access. For example, chown user:group filename would change the ownership of the file to the specified user and group. 

# Syntax
`chown [OPTION]… [OWNER][:GROUP] FILE…`

`chown [OPTION]… –reference=RFILE FILE… `

Read: This permission allows the user to read files in directories, it lets the user read directories and subdirectories stored in it.
Write: This permission allows a user to modify and delete a file. Also, it allows a user to modify its contents (create, delete, and rename files in it) for the directories. Unless the execution permission is given to directories changes do affect them.
Execute: This permission on a file allows it to get executed. For example, if we have a file named php.sh so unless we don’t give it execute permission it won’t run.


# Options

| Option        | Description   |
| ------------- | ------------- |
| **-R** | Apply the permission change recursively to all the files and directories within the specified directory.
| **-v** | It will display a message for each file that is processed. while indicating the permission change that was made.
| **-c** | It works same as `-v` but in this case it only displays messages for files whose permission is changed.
| **-f** | It helps in avoiding display of error messages.
| **-h** | Change the permissions of symbolic links instead of the files they point to.


# Frequently Asked Questions for “chown” in Linux.
## 1) How do I view the current permissions of a file or directory?
```
ls -l
```

## 2) To see all the permissions that a particular directory or file has.
`ls -l example`


## 3) What are the different types of permissions in Linux, and what do they mean?
There are three types of permissions in Linux: 

* read (`r`)
* write (`w`)
* execute (`x`)

They are applied to:

* owner (`u`)
* group (`g`)
* other (`o`)


# Conclusion
The **chown** command allows you to change the ownership of files and directories. This is another important tool for securing file and directory access.
One must have a good understanding of `chown` command in Linux so he/she can manage the change in the file owner or groups, basically simplification in user management.