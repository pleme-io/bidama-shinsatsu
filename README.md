# bidama-shinsatsu

shinsatsu (診察): a medical examination — the credential doctor: providers (Azure, AWS, Google Cloud, nerai), the failure classes their credential helpers show, and for each a diagnosis, remediation steps with their flow (plain, device, browser) and a verify step; `prompt_of` reads the URL and code a device flow prints

shinsatsu (診察): a blue bidama: a medical examination — the credential doctor

## Use

In a project's Bluefile:

```
source("bidama-shinsatsu", "github:pleme-io/bidama-shinsatsu", "bidamas")
```

Then run `blue lock .` and load it from a `.b` file:

```
use("shinsatsu", ...)
```

## Develop

```
nix flake check
BLUE_PATH=bidamas blue test bidamas/shinsatsu/shinsatsu.b
```

`nix flake update blue` takes a new blue.

## History

Split from pleme-io/blue's `bidamas/shinsatsu` with its history.
