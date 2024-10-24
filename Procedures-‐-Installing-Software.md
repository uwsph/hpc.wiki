A computing cluster is of limited value, without software. Being a shared environment, multiple versions of various applications may be required. In addition, users may need access to older software or library releases to rerun an analysis. To accommodate these needs, we utilize multiple methods, each having their own pros and cons.

# Packages (deb / apt)

Package based installation is great for common utilities and system libraries where users rarely need a specific version. For example, a text editor, web browser, or file transfer utility. In contrast, this isn't the best choice for something like R, where version changes can break the user's scripts.

# Source

# Containers