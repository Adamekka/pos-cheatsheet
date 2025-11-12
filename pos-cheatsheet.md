# POS Cheatsheet

## IPv4

```cisco
interface
description
ip address x.x.x.x x.x.x.x
no shutdown
```

## IPv6

### Povolíme IPv6 na routeru

```cisco
ipv6 unicast-routing
```

### Nastavíme adresy

```cisco
interface
description
ipv6 address xxxx::x/64
ipv6 address fe80::1 link-local
no shutdown
```

## VLAN

### Vytvoříme VLAN

```cisco
vlan 67
name
```

### Access

```cisco
interface
description
switchport mode access
switchport access vlan 67
no shutdown
```

### Trunk

```cisco
interface
description
switchport mode trunk
switchport trunk allowed vlan 67,69
no shutdown
```

### Router on a stick

Na switch trunk, na router encapsulation

```cisco
interface g0/0.10
description
encapsulation dot1q 10
ip address x.x.x.x x.x.x.x

interface g0/0
no shutdown ! Fyzický port zapnout
```

## OSPF

```cisco
router ospf 1
network x.x.x.x x.x.x.x area 0 ! Pro všechny kromě ISP
                               ! Maska je wildcard
passive-interface ! Pro všechny kde máme PC
default-information originate ! Pro router který je zapojen k ISP
ip route x.x.x.x x.x.x.x x.x.x.x
```

## NAT

```cisco
ip nat inside ! Pro všechny interfaces v síti
ip nat outside ! Pro ISP interface
access-list 1 permit x.x.x.x x.x.x.x ! Pro všechny kde máme PC
                                     ! Maska je wildcard
ip nat pool NAT_POOL x.x.x.x x.x.x.x netmask x.x.x.x ! Rozsah IP pro překládání
ip nat inside source list 1 pool NAT_POOL overload
```
