# Changes to embassy-net 0.9.1, for RIGROLL

Branch `rigroll-embassy-net-0.9.1` of the fork `geekabit-nl/embassy`: embassy-net 0.9.1 (tag `embassy-net-v0.9.1`) with the changes below, used by RIGROLL (open firmware for the Rigol DP832) through `[patch.crates-io]` on a tag of this branch. Tags are never moved; a new change is a new tag. The changed file is `src/lib.rs`, every change marked `RIGROLL` there. Needs smoltcp with every advertised prefix going to SLAAC (`geekabit-nl/smoltcp`, branch `rigroll-0.13.1`).

- Every SLAAC address kept. smoltcp's SLAAC forms an address for each prefix a router advertises, but embassy-net took the first non-link-local one as its IPv6 configuration and, applying the configuration, rebuilt the interface's addresses from IPv4, that one and the link-local address, dropping the rest. With a router advertising a global prefix and a ULA (a FritzBox, 22 November 2026), the unit had the ULA only. Now the others are remembered (`slaac_more`) and added after the link-local address, so that with too little room a further prefix goes, not the link-local address. `config_v6()` still names one.

- `Stack::for_each_address`: every address the interface has, so that mDNS can give them all.

- NTP servers from DHCP (feature `dhcpv4-ntp`, off by default): the DHCP client asks for option 42 as well (`set_parameter_request_list(&[1, 3, 6, 42])`) and keeps each DHCP packet in a buffer in `StackResources` (`set_receive_packet_buffer`, 1432 bytes: the largest message smoltcp asks for with option 57, as a longer one would not be copied and leave an older packet behind). On a lease, the servers are read from option 42 of that packet, only if it is the DHCPACK for the address given; `Stack::dhcp_ntp_servers()` returns at most `MAX_NTP_SERVERS` (3), empty without a lease or option 42, cleared when the lease goes. Costs nothing without the feature. Asked for by max2ocpp and RIGROLL alike (6 December 2026).

- `Cargo.toml`: `embassy-time`, `embassy-sync` and `embassy-net-driver` by version only, without `path`, so that as a git dependency they come from crates.io like everything else's (a second `embassy-time-driver` would conflict on its `links`).

Meant to be offered upstream once smoltcp settles every prefix (smoltcp-rs/smoltcp#1165).
