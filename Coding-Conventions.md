- An alias should be named with **English letters** , **underscores** and **Dollar Sign**. `+` and `-` are ONLY allowed at the beginning of an alias for special functions.

- There should be **NO** `;` at the end of a line. 

- `;` is **NOT allowed** at the end of a code block.

- Except for scenes that require special functions such as radial radio menu, `""` is **ONLY allowed** to enclose code blocks consisting of multiple commands, which means that it is **NOT** allowed to enclose bind **key names** or **alias names**.

- For **abstract** aliases, they should start with `$`, for example `$temp`.

- For **concrete** aliases, to avoid conflicts, they should start with `<generalClass>`. For CSRM, it's `csrm`.

  > All <(general)Class> and <function> 's name only allow English letters, and special symbols such as underscores are **NOT** allowed.

- For aliases belonging to an Addon, they should start with `<generalClass><addon>`.

- The general naming method is `<generalClass><addon>_<firstClass><function>_<secondClass>......`.

- For classes associated with Ticker, their class name should be `TTask<index>`.

- For triggers in Ticker, the naming rules are `<generalClass>Ticker_<ticker>`.

- All loops triggered by `exec_async` must have a start check. When a loop starts, it should invalidate all other loops' trigger aliases.

  > This means that having multiple loop files triggering the same alias at the same time is not allowed.
  > Running multiple `exec_async` at the same time to increase the trigger frequency has been proven to be ineffective. The trigger frequency will not exceed the player's FPS. Using `sleep 1` to claim "trigger every 1ms" is initially unsuccessful and impossible. The only result of this is that the delay between alias triggers becomes difficult to estimate.

- The file containing `exec_async` must have multi-load detection. The recommended multi-load behavior is `quit`.

- Abuse of `bind` is not allowed. For each key, the corresponding `bind` should only exist **ONCE**, and all `bind` should be concentrated in **one file** to facilitate user customization.

