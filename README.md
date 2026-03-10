# WPA Enterprise Relay

Plugin for [airgeddon](https://github.com/v1s1t0r1sh3r3/airgeddon) for automated WPA Enterprise Relay attack.

## Usage

Using Airgeddon:
`10. Enterprise attacks menu` -> `10.  WPA 2 Enterprise Relay`

There will be 2 options:
```
"4.  Attack without deauth" -> just relay (2 WiFi adapters needed)
"5.  Attack with mass deauth" -> use aireplay-ng to deauth clients (3 WiFi adapters needed)
```

## Instalation

Structure for this to work:
```
├── airgeddon.sh
├── language_strings.sh
└── plugins
    ├── mass_deauth.py
    ├── wpa_sycophant
    │   ├── wpa_supplicant
    │   │   └── wpa_supplicant
    │   └── wpa_sycophant.sh
    └── wpe_relay.sh
```

[Link](https://github.com/sensepost/wpa_sycophant/releases/tag/v1.0) to Wpa_sycophant

### Troubleshooting
List of possible problems:
- [if libssl1.0 or multiarch-support needed](https://unix.stackexchange.com/questions/688268/package-libssl1-0-0-has-no-installation-candidate)

## TODO
- [ ] Add functionality with mac addresses (e.g. spoofing, using specific mac-address)
- [ ] Add deauth for all found clients (to prevent self-deauthentication) 
- [ ] Add more languages
- [ ] Maybe something more

## Information about attack

- https://github.com/koutto/pi-pwnbox-rogueap/wiki/13.-WPA-WPA2-Enterprise-(MGT)-Rogue-AP-Evil-Twin

## Advisory

This plugin should be used for authorized penetration testing and/or educational purposes only. The author or of any other collaborator are not responsible for any harm caused by the use of this plugin.