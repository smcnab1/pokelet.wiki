# Build Pokelet from source

Pokelet is a native macOS application using Swift and Apple frameworks. Contributors should read [CONTRIBUTING.md](https://github.com/smcnab1/pokelet/blob/main/CONTRIBUTING.md) before making changes.

## Prerequisites

- A Mac running a compatible version of macOS.
- **Xcode 16 or later**, with the appropriate macOS SDK and command-line tools selected.
- Git.

## Clone and open

```sh
git clone https://github.com/smcnab1/pokelet.git
cd pokelet
open Pokelet.xcodeproj
```

Choose the **Pokelet** scheme in Xcode and use **Product → Run**. This launches a local development build; only run input-sensitive scenarios with an approved test plan.

To build without launching the app:

```sh
./script/build_and_run.sh --build
```

## Basic validation

From the repository root, run the checks relevant to your change:

```sh
./script/lint_swift.sh
swift test -Xswiftc -warnings-as-errors
./script/test_native.sh
python3 script/check_docs.py
ruby script/check_issue_forms.rb
```

The release process includes additional packaging, integrity and controlled manual acceptance checks. See [the maintainer release checklist](https://github.com/smcnab1/pokelet/blob/main/docs/RELEASE_CHECKLIST.md). Do not publish a locally built installer as an official Pokelet release.

## Contributing

Create a branch from `main`, make a focused change, test it and submit a pull request. Use [the existing issue forms](https://github.com/smcnab1/pokelet/issues/new/choose) for confirmed bugs and defined enhancements. Report vulnerabilities privately via the [security policy](https://github.com/smcnab1/pokelet/security/policy).
