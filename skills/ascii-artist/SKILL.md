## ASCII Box Art Guidelines

When creating ASCII box diagrams in documentation, use proper alignment to
ensure borders render correctly.

### Box Structure Rules

1. **Use Unicode box-drawing characters:**

    - Corners: `┌` `┐` `└` `┘`
    - Horizontal: `─`
    - Vertical: `│`

2. **Calculate content width first:**

    - Find the longest content line
    - All lines must match this width (pad shorter lines with spaces)

3. **Alignment algorithm:**

    ```python
    max_width = max(len(line) for line in content_lines)
    top    = "┌" + "─" * max_width + "┐"
    bottom = "└" + "─" * max_width + "┘"
    for line in content_lines:
        padded = "│" + line.ljust(max_width) + "│"
    ```

4. **Validation:**
   - Basic: `python scripts/validate_ascii_boxes.py --fix <file.md>`
   - Advanced: `python scripts/validate_ascii_boxes.py --advanced <file.md>`

### Unicode Normalization Requirements

5. **Mandatory Unicode codepoints for box-drawing characters:**

    | Character | Name | Codepoint | Usage |
    |-----------|------|-----------|--------|
    | `┌` | BOX DRAWINGS LIGHT DOWN AND RIGHT | U+250C | Top-left corner |
    | `┐` | BOX DRAWINGS LIGHT DOWN AND LEFT | U+2510 | Top-right corner |
    | `└` | BOX DRAWINGS LIGHT UP AND RIGHT | U+2514 | Bottom-left corner |
    | `┘` | BOX DRAWINGS LIGHT UP AND LEFT | U+2518 | Bottom-right corner |
    | `─` | BOX DRAWINGS LIGHT HORIZONTAL | U+2500 | Horizontal lines |
    | `│` | BOX DRAWINGS LIGHT VERTICAL | U+2502 | Vertical lines |

6. **Prohibited characters and patterns:**

    - **NO trailing backslashes:** Lines must never end with `\` characters
    - **NO escape sequences:** Avoid `\n`, `\t`, `\"` in box content
    - **NO hidden Unicode:** No zero-width spaces (U+200B), bidirectional controls
    - **NO mixed encodings:** Use consistent UTF-8 throughout

### Cross-Platform Compatibility

7. **Line ending standards:**
   - Use LF (`\n`) line endings consistently
   - Avoid mixing CR+LF (`\r\n`) with LF endings

8. **Character encoding:**
   - Files must be UTF-8 encoded
   - Use Unicode normalization form NFC
   - Avoid combining characters within box-drawing areas

### Advanced Validation

9. **Enhanced checks (use `--advanced` flag):**
   - Detects trailing escape characters
   - Validates Unicode codepoint consistency
   - Identifies hidden/non-printable characters
   - Checks for display-breaking character sequences

### Example - Properly Aligned Box

```
┌──────────────────────────────────┐
│  Line 1: Short                   │
│  Line 2: This is a longer line   │
│  Line 3: Medium length           │
└──────────────────────────────────┘
```

Note: All content lines have the same width so right border `│` aligns.
