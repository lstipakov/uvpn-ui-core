# uvpn-ui-core

> [!WARNING]
> uvpn-ui-core is under active development and **not yet ready for
> production use**.

uvpn-ui-core holds the user interface code shared by the
[uvpn](https://github.com/microvpn/uvpn) clients. Logic and presentation
that do not depend on a platform live here once, and each client pulls them
in and adds only what is specific to its platform:

- [uvpn-android](https://github.com/microvpn/uvpn-android): Android
- [uvpn-darwin](https://github.com/microvpn/uvpn-darwin): macOS and iOS
- [uvpn-windows](https://github.com/microvpn/uvpn-windows): Windows

## License

uvpn-ui-core is developed and owned by Clavenza Srl and licensed under the
[Mozilla Public License 2.0](COPYING) (see [LICENSING.md](LICENSING.md)).
Contributions are accepted under the [Contributor License Agreement](CLA.md).
