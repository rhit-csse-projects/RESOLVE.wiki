This repository maintains CI checks for both license and general formatting, and these will fail if standards are not met. Thankfully, the project contains maven configurations for automatically formatting and adding license information to new files.

## License
After creating a new file, run `mvn license:format` to append the required license header to all new files.

## Formatting
Prior to making any commit, run `mvn net.revelc.code.formatter:formatter-maven-plugin:2.29.0:format` to ensure all files are formatted according to the project specifications.