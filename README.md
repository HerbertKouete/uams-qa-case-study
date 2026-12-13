# UAMS Grade-Saving QA Case Study

This case study documents my individual testing work for a software testing lab at MADI. I tested the grade-saving workflow in a desktop university academic management application. A classmate and I reviewed each other's work.

## Automated UI test

1. Open the grade-entry form.
2. Enter `75` in the grade field.
3. Press **Enter** to trigger the save command.
4. Verify that the saved-grade field displays `75`.

**Observed result:** The automated UI test passed in Visual Studio. The screenshot below shows the passing test and its recorded duration of 7.9 seconds.

![Visual Studio Test Explorer showing CodedUITestMethod1 passed in 7.9 seconds](assets/grade-save-test.png)

## Grade validation

A separate CSV-driven unit test checked the valid boundaries and values just outside them. Each case started with a saved grade of `75`.

| Input | Expected behavior | Expected saved grade |
|---:|---|---:|
| `0` | Accept the lower boundary | `0` |
| `100` | Accept the upper boundary | `100` |
| `-1` | Reject the input and retain the previous grade | `75` |
| `101` | Reject the input and retain the previous grade | `75` |

## Troubleshooting

The recorded mouse click on the Save button was blocked during automated playback. I revised the test to enter the grade with the keyboard and press **Enter** to trigger the save command. The test then asserted that the saved-grade field displayed `75`.

## Test scope

The UI test checked the displayed value immediately after saving. Persistence after closing and reopening the application would require a separate test.

**Tools:** Visual Studio, Coded UI, and CSV test data.
