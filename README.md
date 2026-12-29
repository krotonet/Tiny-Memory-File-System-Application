# Tiny Memory File System Application

An in-memory file system application built in C# with a Windows Forms GUI. It stores files in memory and supports adding, removing, listing, saving, and encrypting/decrypting files, using .NET cryptography and concurrent collections.

## Features

- **In-memory file storage:** Files are held in memory in a concurrent dictionary.
- **Graphical user interface:** A WinForms GUI for working with the in-memory files.
- **Encryption and decryption:** Files can be encrypted and decrypted with a password using .NET cryptography (AES with PBKDF2 key derivation).
- **Save to disk:** A stored file can be saved back to a local path.

## Usage

1. **Add a File:** Click "Add File" to select a file from your local system and add it to the in-memory file system.
2. **Remove a File:** Select a file from the list and click "Remove File" to delete it from the in-memory file system.
3. **List Files:** Click "List Files" to display all files currently stored in the in-memory file system.
4. **Encrypt a File:** Select a file, enter a password, and click "Encrypt File" to encrypt it.
5. **Decrypt a File:** Select an encrypted file, enter the password used for encryption, and click "Decrypt File" to decrypt it.
6. **Save a File:** Select a file and click "Save File" to save it to a location on your local system.

## Project structure

- `TinyMemFSApp/TinyMemFS.cs` - The in-memory file system implementation, including encryption and decryption.
- `TinyMemFSApp/Form1.cs` - The WinForms user interface.
- `TinyMemFSApp/Program.cs` - Application entry point.
- `TinyMemFSApp/TinyMemFSApp.csproj` - Project file.
