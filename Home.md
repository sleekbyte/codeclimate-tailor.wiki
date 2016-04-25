[![Tailor](https://cloud.githubusercontent.com/assets/1350704/9867389/18ae2e06-5b3b-11e5-9b37-72a3e9621b9c.png)](https://tailor.sh)

[Tailor][] is a cross-platform [static analysis][] and [lint][] tool for source code written in Apple's [Swift][] programming language. It analyzes your code to ensure consistent styling and help avoid bugs.

[Tailor]: https://tailor.sh
[static analysis]: https://en.wikipedia.org/wiki/Static_program_analysis
[lint]: https://en.wikipedia.org/wiki/Lint_(software)
[Swift]: https://swift.org

**Language:** [Swift][]

**Checks:** 31

**Categories:** Style, Bug Risk, Complexity

**Tailor Version:** 0.9.0

### Enable the Engine

To enable Tailor analysis, add the following to your `.codeclimate.yml` configuration file:

```yaml
engines:
  tailor:
    enabled: true

ratings:
  paths:
  - "**.swift"
```

You can also enable the engine via the CLI with `codeclimate engines:enable tailor`. This will create a default configuration file for you if you don't already have one.

More information about the CLI is available in the README here: https://github.com/codeclimate/codeclimate.

### Configure the Engine

Configuration documentation is available here: https://github.com/sleekbyte/tailor#configuration.

### Understand the Engine

For more information about all the checks available and their configuration options, please check out the documentation here: https://github.com/sleekbyte/tailor/wiki.