## References

- <https://xdebug.org/>
- <https://ddev.readthedocs.io/en/stable/users/debugging-profiling/step-debugging/>
- <https://code.visualstudio.com/docs/editor/debugging#_launch-configurations>
- <https://github.com/vim-vdebug/vdebug>

## VS Code

If you set `configure_vscode: true` in `default.config.yml` before running the playbook in this project, then you should have VS Code installed along with the Xdebug plugin.

Your Drupal (or other PHP) project should have `.vscode/launch.json`. If not, then copy [launch.json](https://ddev.readthedocs.io/en/stable/users/snippets/launch.json) from the DDEV docs site. Consider committing it to the repository so that we do not need an extra step for this project.

### Start an Xdebug session

1. Start the project if needed: `ddev start`.
2. Enable Xdebug: `ddev xdebug on` (or just `ddev xdebug`).
3. Open VS Code.
   a. From the command line, `code`. You can also specify a file to edit, like `code docroot/index.php`.
   b. Using Spotlight, search for "Visual Studio Code" (not "VS Code").
4. From the File directory, choose "Open Folder..." and choose your project. Editing a file in your project is not enough.
5. Edit some file.
6. Set a breakpoint. One way is to click to the left of the line number.
7. Open the "Run and Debug" panel (Command-Shift-D).
8. Click on the green triangle next to "Listen for Xdebug". If necessary, select that from the list of debug options. VS Code is now listening on the Xdebug port (`:9003` by default).
9. In a browser, open a web page. Choose one that will exercise the breakpoint from Step 6.
10. VS Code should grab the focus and go to the breakpoint. You are in business!

VS Code remembers stuff from your previous editing session, so you may be able to skip Step 4 most of the time.

After Step 7, your VS Code window should look something like this. "Listen for Xdebug" is near the upper left corner.

<img width="1136" alt="VS Code with Xdebug" src="https://github.com/harvard-web-publishing/mac-dev-playbook/assets/1170799/9fd3f77b-394a-4615-a850-93dae0418ddd">

## Vim

If you set `configure_vim: true` in `default.config.yml` before running the
playbook in this project, then you should have MacVim installed along with the
Vdebug plugin.

### Setup

Todo: Automate these steps. Find a better way to set path maps.

1. Tell the Vim help system where to find the docs. Start vim and
   `:helptags ALL`
2. Add the lines below to `~/.vimrc`:

```vim
" Vdebug configuration
augroup xdebug
  au!
  au VimEnter * VdebugOpt port 9003
  au VimEnter * let g:vdebug_options.path_maps = {'/var/www/html': $HOME . '/Sites/Harvard/hwp-curie'}
  au VimEnter * let g:vdebug_options.watch_window_style = 'compact'
augroup END
```

### Start an Xdebug session

0. For full instructions, `:help Vdebug`.
1. Start the project if needed: `ddev start`.
2. Enable Xdebug: `ddev xdebug on` (or just `ddev xdebug`).
3. Edit some file.
4. Set a breakpoint: `:Breakpoint`.
5. Tell Vim to listen on Port `:9003`: `<F5>` or `:python3 debugger.run()`.
6. In a browser, open a web page. Choose one that will exercise the breakpoint from Step 4.
7. Switch to Vim.

After the last step, you should see something like this screenshot:

<img width="1307" alt="Screenshot 2024-02-09 at 2 07 49 PM" src="https://github.com/harvard-web-publishing/mac-dev-playbook/assets/1170799/a039aaeb-28d9-4c94-882a-bd742bc1036c">

### Vdebug cheat sheet

For more information, `:help VdebugCommands`.

| Action        | Key    | Command line                        |
| ------        | ---    | ----------------------------------- |
| Run           | `<F5>` | `:python3 debugger.run()`           |
| Step over     | `<F2>` | `:python3 debugger.step_over()`     |
| Step in       | `<F3>` | `:python3 debugger.step_into()`     |
| Step out      | `<F4>` | `:python3 debugger.step_out()`      |
| Run to cursor | `<F9>` | `:python3 debugger.run_to_cursor()` |
| Detach        | `<F7>` | `:python3 debugger.detach()`        |
| Stop/close    | `<F6>` | `:python3 debugger.close()`         |

## Troubleshooting

### You do not see the green triangle in Step 8 (VS Code)

- Make sure your Drupal project has the file `.vscode/launch.json`.
