# Project Settings (`settings.json`) Guide

This document explains how to edit and use the `settings.json` file for this project. The file controls environment integration, preferred language, remote operations, and Neovim settings.

## Editing `settings.json`

- Open the `settings.json` file located in your project root directory using your preferred text editor.

## Configuration Options

| Key       | Type      | Description                                                          | Example        |
|-----------|-----------|----------------------------------------------------------------------|----------------|
| **editor**   | string    | The command-line editor to use for opening files. Accepts executable names like `"nvim"`, `"code"` (for VSCode), etc. | `"editor": "nvim"` |
| **language** | string    | The file extension (with dot) corresponding to the language you program in. For Python, use `".py"`, for JavaScript `".js"`, etc. | `"language": ".py"` |
| **remote**   | boolean   | If `true`, the project will attempt to push changes to a remote repository when tasks complete. If `false`, no pushing will occur automatically. | `"remote": false` |
| **nvim**     | boolean   | If `true`, enables Neovim integration features. If `false`, disables related functionality. | `"nvim": true` |

### Example

```json
{
  "editor": "nvim",     
  "language": ".py",     
  "remote": false,       
  "nvim": true           
}
```

## How to Change a Setting

1. Open `settings.json` in your editor.
2. Modify the value for the corresponding key.
   - To change the editor to VSCode: `"editor": "code"`
   - To work with JavaScript files: `"language": ".js"`
   - To enable remote pushes: `"remote": true`
   - To disable Neovim integration: `"nvim": false`
3. Save the file. The next run of the project will use the new settings.

## Notes

- Use **valid JSON syntax**: Property names and string values must be inside double quotes; Boolean values use `true` or `false` (no quotes).

If you encounter issues, check for correct syntax or refer to this document for clarification of each option.