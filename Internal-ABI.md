ifdef::env-github[]
:tip-caption: :bulb:
:note-caption: :information_source:
:important-caption: :heavy_exclamation_mark:
:caution-caption: :fire:
:warning-caption: :warning:
endif::[]

:toc: macro
:toc-title:
:toclevels: 2

toc::[]

Documentation of the internals of Netdisco to aid the implementation
of new device and driver support.

== Arpnip

=== Nodes

Uses `store` phase and `App::Netdisco::Util::Node::store_arp()` so
all that's needed is to populate `vars->{'v4arps'}` and `vars->{'v64arps'}`.

This structure is:

[source,perl,indent=0]
----
{
}
----

=== Hooks

