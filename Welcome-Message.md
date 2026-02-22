When Rabbit GRBL starts (power on or reset), it sends a welcome message to confirm:

- the firmware is running
- the version installed
- the build date

The welcome message format is:
```text
Rabbit GRBL vx.Xx Build yyyymmdd
```
### Example
```text
Rabbit GRBL v1.5 Build 20260222
```

```Rabbit GRBL vx.Xx Build x``` for Example 

### Message Breakdown

| Part | Meaning |
|------|---------|
| Rabbit GRBL | Firmware name |
| v1.5 | Major and minor firmware version |
| Build 20260222 | Build date in format YYYYMMDD |

In the example above:

- **Version:** 1.5  
- **Build Date:** 22 February 2026  

---