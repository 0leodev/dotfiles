### CPU stats missing from the bar?

<img width="172" height="37" alt="image" src="https://github.com/user-attachments/assets/ec69c4c6-5a35-41b9-aa95-f692b0cf87e7" />

If the CPU stats don't show up in the bar, the script probably isn't executable. Fix it with:

```bash
chmod +x ~/.config/omarchy/bar/scripts/cpu
```

Then restart the bar to apply the change.

```bash
omarchy restart shell
```

### Customize dock bar

Hide the bar when in home screen:
```bash
omarchy dock visibility hidden
```

Add a background card to the bar when in home screen:
```bash
omarchy dock background glassy
```
