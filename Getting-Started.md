## Basic Workflow

1. Create a new directory for your project:
   ```bash
   mkdir my-gamemode
   cd my-gamemode
   ```

2. Initialize a new project:
   ```bash
   pawnctl init
   ```

3. Follow the interactive prompts to set up your project:
   - Project name (defaults to your directory name)
   - Project description
   - Author name
   - Project type (gamemode, filterscript, or library)
   - Editor preference (VS Code, Sublime Text, Other/None)
   - Git repository initialization
   - Server package download
   - Compiler options

4. After initialization, your project structure will look like this:
   ```
   my-gamemode/
   ├── gamemodes/
   │   └── my-gamemode.pwn     # Main gamemode file
   ├── filterscripts/
   ├── includes/
   ├── plugins/
   ├── scriptfiles/
   ├── pawn.json               # Project manifest
   ├── config.json             # Server configuration
   └── .vscode/                # VS Code configuration (if selected)
   ```

5. Edit your gamemode file in `gamemodes/my-gamemode.pwn`

6. Build your project:
   ```bash
   pawnctl build
   ```

7. Start the server:
   ```bash
   pawnctl start
   ```

## VS Code Integration

If you selected VS Code as your editor during initialization:

1. Open your project in VS Code

2. Use the following shortcuts:
   - `Ctrl+Shift+B` to build your project
   - `F5` to start the server

## Customizing Your Project

### Modifying Compiler Options

Edit the `pawn.json` file to change compiler settings:

```json
"compiler": {
  "input": "gamemodes/my-gamemode.pwn",
  "output": "gamemodes/my-gamemode.amx",
  "includes": ["includes", "gamemodes"],
  "constants": {
    "MAX_PLAYERS": 50,
    "DEBUG": 1
  },
  "options": ["-d3", "-;+", "-(+", "-\\+", "-Z+"]
}
```

### Server Configuration

Edit `config.json` to customize your server settings:

```json
{
  "name": "my-gamemode | open.mp server",
  "pawn": {
    "main_scripts": ["my-gamemode 1"]
  }
}
```

## Next Steps

- Add filterscripts to the `filterscripts/` directory
- Create or download include files in the `includes/` directory
- Use `pawnctl build` to compile after making changes
- Use `pawnctl start` to test your changes

## Troubleshooting

If you encounter issues:

- Run commands with `--verbose` flag for detailed output
- Ensure the compiler is properly installed
- Check error messages during build for syntax issues
- Verify that your PAWN code follows proper syntax