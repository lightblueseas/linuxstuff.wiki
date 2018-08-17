You can define an alternative shortcut for lock your screen in lubuntu.

Note: make a backup from this config file before you make the change.

For instance if you was before windows user and want to lock the screen with the shortcut "Window Logo + L" you add the following lines in the config file ~/.config/openbox/lubuntu-rc.xml. 

```xml
    <!-- Alternative for lock the screen on "Window Logo + L"-->
    <keybind key="W-l">
      <action name="Execute">
        <command>lxsession-default lock</command>
      </action>
    </keybind>
```