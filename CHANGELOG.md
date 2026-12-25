# daisyui-timepicker

## 0.2.0

### Minor Changes

- 28d5e85: Deleting all the text in the field now clears the value on blur. Before, the old time came back and there was no way for a user to empty an optional field.
  
  Also fixed: a change to `min`, `max`, `step` or `hour-cycle` made while the panel is open now shows once it closes, Escape and form reset now drop half-typed text, and a field no longer stays invalid after unparsable text was reverted.

## 0.1.1

### Patch Changes

- d55316c: Set up automated releases via changesets and npm OIDC trusted publishing.
