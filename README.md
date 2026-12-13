# UAMS Grade-Saving QA Case Study

This case study documents my individual testing work for a software testing
lab at MADI. I tested the grade-saving workflow in a desktop university
academic management system. A classmate and I reviewed each other's work.

## What I worked on

- Automated the grade-saving workflow using Visual Studio Coded UI.
- Investigated why the recorded click on the Save button failed during test playback.
- Used CSV test cases to check how the system handles valid and invalid grades.

## Automated UI test

| Step | Action | Expected result |
|---|---|---|
| 1 | Open the grade-entry form and enter `75`. | The input field contains `75`. |
| 2 | Press Enter to trigger the save command. | The saved-grade field displays `75`. |

**Result:** The automated UI test passed in the documented Visual Studio run.

## Grade validation

The data-driven unit test checked both ends of the valid range and values
just outside it. Each test case started with a saved grade of `75`.

| Input | Expected behavior | Expected saved grade |
|---:|---|---:|
| `0` | Accept the lower boundary | `0` |
| `100` | Accept the upper boundary | `100` |
| `-1` | Reject the input and retain the previous grade | `75` |
| `101` | Reject the input and retain the previous grade | `75` |

## Troubleshooting

The recorded mouse click on the Save button was blocked during automated
playback. I revised the test to enter the grade using the keyboard and
press Enter to trigger the save command. The test then checked the value
in the saved-grade field.

## Test scope

The UI test verified the displayed value immediately after saving.
Checking whether the grade persists after closing and reopening the
application would require a separate test.

## Tools

Visual Studio, Coded UI, and CSV test data.
