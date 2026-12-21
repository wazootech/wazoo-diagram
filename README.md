# Wazoo Diagram

Wazoo Diagram renders the internal representation of a World (its objects, links, groups, and evidence) inside any frontend application.

Not to be confused with [wazoo-diagrams](https://github.com/wazootech/wazoo-diagrams) (plural), the hand-inked gallery explaining how Wazoo works. This repository (singular) is the tool that diagrams the contents of a World.

## Status

Proposal stage. Two design records live here:

- [Issue #1](https://github.com/wazootech/wazoo-diagram/issues/1): the agent skill, design tokens, HTML/SVG templates, and export path for visualizing Worlds.
- [Issue #2](https://github.com/wazootech/wazoo-diagram/issues/2): the embeddable frontend component. A portable diagram document, a framework-agnostic core renderer, a Web Component, a copy-paste React component, and thin integration documentation for other frameworks.

One design rule is locked: the component takes diagram data, or a host-supplied fetcher callback, and never takes a Worlds token directly. Authentication stays in the host application.

## Related

- [Wazoo](https://wazoo.dev) and [Worlds](https://github.com/wazootech/worlds-sdk-ts), the memory substrate.
- [Atlas](https://github.com/wazootech/atlas), the operator surface that will consume this component for its Map view.
- [WorldsKit](https://github.com/wazootech/worlds-kit), the React composition library for Worlds.

## License

MIT. See [LICENSE](LICENSE).
