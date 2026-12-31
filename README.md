<h1 align="center" style="margin-top: 0px;">dangerfile</h1>

## Description
The `dangerfile` is used for checking PRs in `space-code` projects. More info can be found here: https://danger.systems.

Checks for certain rules and warns if needed.

## Usage
Add the following line to the `Dangerfile` of your project:

```ruby
danger.import_dangerfile(github: 'space-code/dangerfile')
```

To ignore a specific warning, add its exact text to the PR description:

```
> Danger: Ignore "Public API changed but no documentation updates found"
```

## Author
Nikita Vasilev, nv3212@gmail.com

## License
dangerfile is available under the MIT license. See the LICENSE file for more info.