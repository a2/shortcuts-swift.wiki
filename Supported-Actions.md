This is the list of actions supported by _ShortcutsSwift_ so far, and the corresponding functions to create them.

| Action | Function |
|--------|----------|
| Ask for Input | `ask(question:defaultAnswer:)`|
| Change Case | `changeCase(to:)`|
| Choose from Menu | `chooseFromMenu(prompt:items:)`|
| Comment | `comment(_:)`|
| Copy to Clipboard | `copyToClipboard(localOnly:expireAt:)`|
| Get Battery Level | `getBatteryLevel()`|
| If | `conditional(_:_:ifTrue:ifFalse:)`|
| Replace Text | `replaceText(_:replaceWith:caseSensitive:regularExpression:)`|
| Set Low Power Mode | `setLowPowerMode(_:)`|
| Share | `share()`|
| Show Result | `showResult(_:)`|