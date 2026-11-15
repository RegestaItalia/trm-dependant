# trm-dependant

[![TRM License](https://img.shields.io/endpoint?url=https://trmregistry.com/public/shieldio/license/trm-dependant)](https://trmregistry.com/package/trm-dependant)
[![TRM Latest version](https://img.shields.io/endpoint?url=https://trmregistry.com/public/shieldio/version/trm-dependant)](https://trmregistry.com/package/trm-dependant)
[![TRM Installs](https://img.shields.io/endpoint?url=https://trmregistry.com/public/shieldio/downloads/trm-dependant)](https://trmregistry.com/package/trm-dependant)

`trm-dependant` is a sample package that shows how TRM handles dependencies between ABAP packages. It needs [trm-dependency](https://trmregistry.com/package/trm-dependency), so installing it also installs that package. Use the pair to see dependency resolution, install order and uninstall protection in your own system.

## What it installs

| Object | Type | Description |
| --- | --- | --- |
| `ZTRM_DEPENDANT` | ABAP package (DEVC) | Container for the sample |
| `ZTRM_DEPENDANT` | Executable program (PROG) | Report that calls `ZCL_TRM_DEPENDENCY=>GET_DEPENDENCY_TEXT( )` and prints the result |

### Dependencies

| Package | Version range |
| --- | --- |
| [trm-dependency](https://trmregistry.com/package/trm-dependency) | any 1.x release (`>=1.0.0`, below `2.0.0`) |

`ZTRM_DEPENDANT` will not compile without class `ZCL_TRM_DEPENDENCY`, which comes from `trm-dependency`. The package uses the customer namespace (`Z`), has no customizing and no data, and was built on SAP_BASIS 7.52.

## Before you start

1. Install and configure `trm-server` in the target system: [system setup guide](https://docs.trmregistry.com/server/setup/).
2. Install the TRM CLI with `npm install --global trm-client` and connect it to that system: [quick start](https://docs.trmregistry.com/guide/quickstart/).

## Install

```bash
trm install trm-dependant
```

TRM reads the dependency list, picks a release of `trm-dependency` that matches the version range, installs it first and then installs `trm-dependant`.

## Verify

```bash
trm list
```

Both `trm-dependant` and `trm-dependency` should appear. In the SAP system, run program `ZTRM_DEPENDANT` (transaction SE38) and it prints `This text is from the dependency package!`, the text returned by the dependency's class.

## Uninstall

```bash
trm uninstall trm-dependant
```

This removes `trm-dependant` only; `trm-dependency` stays installed. If you try to uninstall `trm-dependency` first, TRM warns that `trm-dependant` still needs it and stops unless you confirm. Read the [uninstall guide](https://docs.trmregistry.com/guide/uninstall-abap-software/) for details.

## Learn more

- [Packages with dependencies](https://docs.trmregistry.com/examples/2_package_with_dependencies/)
- [ABAP dependency management with TRM](https://docs.trmregistry.com/guide/abap-dependency-management/)
- [Install with a lockfile](https://docs.trmregistry.com/examples/3_install_with_a_lockfile/)

## Source

The ABAP source of this package is on GitHub: [RegestaItalia/trm-dependant](https://github.com/RegestaItalia/trm-dependant). It is released under the MIT license.
