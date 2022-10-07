# Frequently Asked Questions
- [The file does not work after deobfuscation](#the-file-does-not-work-after-deobfuscation)
- [After deobfuscation, codes remains obfuscated](#after-deobfuscation-codes-remains-obfuscated)
<br /><br />
### The file does not work after deobfuscation
Several reasons can cause this problem, such as:
- Code virtualization: As mentioned [here](https://github.com/SychicBoy/NETReactorSlayer/wiki/Code-Virtualization) code virtualization currently is not supported by NETReactorSlayer. By default, NETReactorSlayer does not preserve metadata tokens and it causes assembly not to be able to execute virtualized methods, you can fix that by using the following commands: `--preserve-all TRUE` `--keep-types TRUE` `--rem-junks FALSE`.
- Strong-named assembly: Check if the protected file is strong-named and remove the reference to the strong name signature using third-party tools.

### After deobfuscation, codes remains obfuscated
Please refer to the below links. If you still have problems, [submit an issue](https://github.com/SychicBoy/NETReactorSlayer/issues/new/choose).
- [Supported versions](https://github.com/SychicBoy/NETReactorSlayer/wiki/Documentation#supported-versions)
- [Code virtualization](https://github.com/SychicBoy/NETReactorSlayer/wiki/Code-Virtualization)