# Universal Extractor 📦

A powerful, user-friendly command-line tool for extracting compressed files of all types with a single command. No more remembering different extraction commands for different archive formats!

[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-Support-yellow?logo=buy-me-a-coffee)](https://buymeacoffee.com/succinctrecords)

## ✨ Features

- 🎯 **One Command to Rule Them All**: Extract any archive format with a single command
- 🤖 **Auto-Detection**: Automatically recognizes archive types by extension
- 📁 **Smart Folder Creation**: Creates output folders named after the archive
- 🔓 **Automatic Permissions**: Sets 777 permissions on extracted files and folders
- 🔄 **Batch Processing**: Extract all archives in a directory at once
- 🎨 **User-Friendly**: Clean, colorful output with progress indicators
- ⚡ **Fast & Efficient**: Handles multiple files quickly

## 📋 Supported Formats

- **ZIP** (`.zip`) - Native support
- **TAR** (`.tar`, `.tar.gz`, `.tgz`, `.tar.bz2`, `.tbz2`, `.tar.xz`, `.txz`) - Native support
- **GZIP** (`.gz`) - Native support
- **BZIP2** (`.bz2`) - Native support
- **XZ** (`.xz`) - Native support
- **RAR** (`.rar`) - Requires `unrar`
- **7Z** (`.7z`) - Requires `p7zip-full`

## 🚀 Installation

### Prerequisites

Install the required system packages:

**Ubuntu/Debian:**
```bash
sudo apt update
sudo apt install unrar p7zip-full python3
```

**macOS (using Homebrew):**
```bash
brew install unrar p7zip python3
```

### Install the Script

1. **Clone this repository:**
   ```bash
   git clone https://github.com/WB2024/Universal-Extractor-.git
   cd Universal-Extractor-
   ```

2. **Copy the script to your system path:**
   ```bash
   sudo cp extractfile /usr/local/bin/
   sudo chmod +x /usr/local/bin/extractfile
   ```

3. **Verify installation:**
   ```bash
   extractfile --help
   ```

## 📖 Usage

### Basic Usage

```bash
# Extract all archives in the current directory
extractfile

# Extract a specific file
extractfile myarchive.zip

# Extract multiple specific files
extractfile file1.zip file2.tar.gz file3.rar
```

### Advanced Options

```bash
# List all extractable files without extracting
extractfile --list

# Quiet mode (suppress output messages)
extractfile --quiet

# Get help
extractfile --help
```

## 💡 Examples

### Example 1: Extract All Archives

```bash
$ cd ~/Downloads
$ ls
project.zip  photos.tar.gz  backup.rar

$ extractfile
Found 3 archive(s) to extract
📦 Extracting ZIP: project.zip
✅ Successfully extracted to: project
🔓 Set permissions 777 on directory and contents: project
🔓 Set permissions 777 on file: project.zip
📦 Extracting TAR: photos.tar.gz
✅ Successfully extracted to: photos
🔓 Set permissions 777 on directory and contents: photos
🔓 Set permissions 777 on file: photos.tar.gz
📦 Extracting RAR: backup.rar
✅ Successfully extracted to: backup
🔓 Set permissions 777 on directory and contents: backup
🔓 Set permissions 777 on file: backup.rar

==================================================
✅ Successfully extracted: 3
```

### Example 2: Extract Specific File

```bash
$ extractfile archive.zip
📦 Extracting ZIP: archive.zip
✅ Successfully extracted to: archive
🔓 Set permissions 777 on directory and contents: archive
🔓 Set permissions 777 on file: archive.zip
```

### Example 3: List Available Archives

```bash
$ extractfile --list
Extractable files found:
  - data.zip (zip)
  - source.tar.gz (tar)
  - media.rar (rar)
```

## 🛠️ How It Works

1. **Detection**: The script scans the current directory (or specified files) for supported archive formats
2. **Extraction**: Each archive is extracted to a folder with the same name (minus the extension)
3. **Permissions**: Automatically sets 777 permissions on:
   - The extracted output folder
   - All files and subdirectories within
   - The original archive file
4. **Reporting**: Provides clear feedback on success or failure

## 📁 File Structure After Extraction

**Before:**
```
current-directory/
├── project.zip
└── photos.tar.gz
```

**After running `extractfile`:**
```
current-directory/
├── project.zip (now with 777 permissions)
├── project/ (extracted contents with 777 permissions)
│   ├── file1.txt
│   └── file2.txt
├── photos.tar.gz (now with 777 permissions)
└── photos/ (extracted contents with 777 permissions)
    ├── image1.jpg
    └── image2.jpg
```

## ⚙️ Permissions

The script automatically sets **777 permissions** (read, write, execute for everyone) on:
- Extracted directories and all their contents
- Original archive files

**Security Note:** 777 permissions make files accessible to everyone. This is convenient for development environments but may not be suitable for production or shared systems. Use with caution in multi-user environments.

## 🐛 Troubleshooting

### "unrar is not installed" Error
```bash
# Ubuntu/Debian
sudo apt install unrar

# macOS
brew install unrar
```

### "7z is not installed" Error
```bash
# Ubuntu/Debian
sudo apt install p7zip-full

# macOS
brew install p7zip
```

### Permission Denied When Installing
Make sure you use `sudo` when copying to `/usr/local/bin/`:
```bash
sudo cp extractfile /usr/local/bin/
sudo chmod +x /usr/local/bin/extractfile
```

### Command Not Found
Ensure `/usr/local/bin` is in your PATH:
```bash
echo $PATH
```
If it's not there, add this to your `~/.bashrc` or `~/.zshrc`:
```bash
export PATH="/usr/local/bin:$PATH"
```

## 🤝 Contributing

Contributions are welcome! Feel free to:
- Report bugs
- Suggest new features
- Submit pull requests

## 📄 License

This project is free and open-source. Feel free to use, modify, and distribute as needed.

## ☕ Support

If you find this tool helpful, consider buying me a coffee!

[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-Support-yellow?logo=buy-me-a-coffee)](https://buymeacoffee.com/succinctrecords)

## 🙏 Acknowledgments

Built with Python's powerful standard library and community tools.

---

**Made with ❤️ for making file extraction simple and painless**
