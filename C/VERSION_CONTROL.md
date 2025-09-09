# VERSION CONTROL

## Conventional Commits Standard

Genaral form: `type` `description`

- Types:
  - `Add`: Introduce new files, features, functionality, or sections of code. This is one of the most common types.
  - `Docs`: Any change that affects the project's documentation, including README files, inline code comments, or dedicated documentation websites. This type does not touch the application's logic.
  - `Fix`: Resolve a bug or error in the codebase. This type is used to patch incorrect behavior, crashes, or unexpected side-effects.
  - `Init`: The very first commit of a project. It typically sets up the initial structure, boilerplate code, or foundational configuration. This type is used only once per repository.
  - `Refactor`: Restructure existing code without changing its external behavior. The goal is to improve non-functional attributes like readability, performance, or maintainability. It should not introduce new features or fix bugs.
  - `Remove`: Delete files, code, features, or dependencies. This is the opposite of `Add`.
  - `Update`: Improve or modify existing features, code, or dependencies. This is not a bug fix `Fix` or a structural change `Refactor`, but an enhancement or iterative improvement.

- Examples:
  - "Remove unused common_ScaleDetValues method in common.h" 
  - "Refactor optimize the comm.h" 
  - "Fix the crashing issue while power ADC reading"

## GIT BRANCH STRATEGY: Custimized Git Flow

### Branches

- `main`: Represents the production code. It should always be stable and deployable.
- `test`: Represents the testing/staging environment. Code here is being tested by QA.
- `dev`: The main integration branch where features from all developers are combined.

### Work Flow

- `Development`: Each developer works on their own feature branch (e.g., feat/user-login).
- `Integration`: When a feature is complete, the developer creates a Pull Request (PR) to merge their code into the central dev branch.
- `Testing`: Once dev is stable and contains a set of features for a release, it is merged into the test branch. This deployment is for testers.
- `Release`: After testing is passed, the approved code from test is merged into main. This version is now in production.

### Advantages of This Approach

- `Clarity`: The purpose of each branch is clear and maps directly to an environment.
- `Stability`: The main branch is protected and always reflects production.
- `Parallel Development`: Developers can work on features independently without disrupting the main codebase.
- `Structured Testing`: Having a dedicated `test` branch ensures code is validated before going to production.

## Pull Request Template

- Developer x always types a description of PR, when the developer x opens a PR. The description must be overview of the PR.

`An PR template`;

## Changing Description
<!-- Provide a clear and concise overview of the purpose of this PR. What does it change and why? -->
<!-- Example: "This PR adds user authentication middleware to protect the /api/profile endpoint." -->

## Changing Type
<!-- Please select one or more type that this PR applies to. -->

* ✨ A new feature (Add)
* 🐛 Bug fix (Fix)
* ♻️ Refactoring
* 📚 Documentation update (Docs)
* 🗑 Remove feature or files (Remove)
* ⬆️ Dependency update (Update)
* 🧪 Test additions/updates
* 🎨 Style/UX update
* 🔧 Configuration change

## Related Issue
Fix #17 [Add support for DS18B20 temperature sensor]

## Description
The driver implements the 1-Wire communication protocol for the DS18B20 sensor. Key features:

ds18b20_init(): Initializes the GPIO pin and checks for sensor presence.

ds18b20_read_temp(): Sends the convert command, reads the scratchpad, verifies CRC, and returns the temperature in Celsius.

CRC Check: Uses a lookup table to validate data received from the sensor, ensuring reliability.

Example Code: A simple main.c example demonstrates the usage on the STM32F4 Discovery board.

The implementation is platform-agnostic for the 1-Wire timing functions (onewire_write_bit, onewire_read_bit), which must be implemented for the specific target hardware (provided for STM32 HAL in this PR).

## Test Steps
Connect the DS18B20 sensor to the STM32F4 Discovery board:
VDD to 3.3V
DQ to GPIO PIN A.1 (with a 4.7kΩ pull-up resistor to 3.3V)
GND to GND

1. Flash the provided example firmware to the board.
2. Connect a serial terminal (e.g., PuTTY, Tera Term) to the board's USART2 (115200 baud, 8N1).
3. Observe the terminal output. You should see messages like:
> DS18B20 Sensor Found!
>
> Temperature: 23.75 C
>
> Temperature: 23.81 C
>
> ...

4. Test CRC Error Handling: Gently touch the data line to introduce noise. The output should show: "Error: CRC mismatch" and then continue working once the interference stops.

5. Test Sensor Disconnection: Disconnect the data wire. The initialization should fail and output: "Error: No sensor found."

## Screenshots / Screen Recordings

## Checklist
<!-- Please review and check all that apply. -->

- [ ] My code follows the project's style guidelines and best practices.
- [ ] I have performed a self-review of my own code.
- [ ] My code follows the project's C style guidelines (MISRA C compliant where possible).
- [ ] I have added tests that prove my fix is effective or that my feature works.
  - [Note: Hardware-dependent unit tests are not in scope for this PR. Testing was done on target hardware.]
- I have checked for and updated any dependencies if necessary.
