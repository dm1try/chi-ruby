# ruby

For [chi](https://github.com/dm1try/samagotchi), steers a hint when an RSpec run reports no examples. A green-looking `0 examples, 0 failures` summary can mean the path, filter (`-e`/`--tag`), or `.rspec --pattern` loaded no specs. The bundle also checks `parallel_rspec` output.

```sh
chi bundle install /path/to/ruby
```

The hint is only a steer; it does not change the test run. The bundle specs use stubbed execute results and need no network or running chi service.

## Development

```sh
chi bundle check .   # the manifest and its checksums (--fix updates them)
chi bundle test .    # the specs
```

A release is a new `version:` in `manifest.yml` and a tag `v` + that version. chi ships a copy of a tagged version.

MIT license.
