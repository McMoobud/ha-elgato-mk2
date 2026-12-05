# Client certificate — place your files here

This integration needs a client certificate the light will accept during its mutual-TLS handshake.
The light only trusts client certs that **chain to `Elgato Lights Root CA`**, so you can't self-sign —
you reuse the identity the official Elgato **Control Center** app already uses.

Place two PEM files in this folder (they are `.gitignore`d and must never be committed):

- **`client-chain.pem`** — your client **leaf** certificate, immediately followed by the Elgato
  **intermediate** CA certificate (PEM blocks, leaf first).
- **`client.key`** — the private key matching the leaf.

## Getting them from Control Center (Windows example)

The working identity lives in Control Center's process memory while it is connected to a light. The
generic `ElgatoLightsServerLeafCertificate` it holds has `EKU=serverAuth,clientAuth`, so it works as a
client cert.

1. Open Elgato **Control Center** and make sure it can see/control your light (so it's connected).
2. Take a full memory dump of the `ControlCenter` process. On Windows:
   ```
   rundll32.exe C:\Windows\System32\comsvcs.dll, MiniDump <PID> C:\temp\cc.dmp full
   ```
   (Find `<PID>` in Task Manager. Needs admin.)
3. Carve the certs and key out of the dump — the server-leaf **cert + EC private key** are present as
   PEM, and the intermediate/root CAs are DER. A short carving script (see `docs/PROTOCOL.md` for the
   approach) will recover:
   - the leaf cert + its `EC PRIVATE KEY`,
   - the `Elgato Lights Intermediate CA` cert.
4. Assemble:
   ```
   cat leaf.pem intermediate.pem > client-chain.pem
   mv leaf.key client.key
   ```

## macOS example

### Prerequisites

- **Elgato Control Center** installed (available free on the [Mac App Store](https://apps.apple.com/us/app/elgato-control-center/id1498933579))
- **openssl** — included with macOS (verify with `openssl version` in Terminal)

### Steps

Open Terminal and run the following commands one at a time.

1. Set a shortcut to the PKI folder inside the app bundle

```bash
PKI="/Applications/ControlCenter.app/Contents/Resources/ControlCenterSDK_ControlCenterSDK.bundle/Contents/Resources/pki_Key_Light_Air_Mk2"
```

Verify the files are there:

```bash
ls "$PKI"
# Should show: intermediate.crt.pem  intermediate.key.pem  root.crt.pem
```

2. Generate a new private key for your client cert

```bash
openssl ecparam -name prime256v1 -genkey -noout -out client.key
```

3. Generate a certificate signing request (CSR)

```bash
openssl req -new -key client.key -out client.csr \
  -subj "/C=US/ST=California/O=Corsair Memory, Inc./CN=ElgatoLightsClient"
```

4. Sign the CSR with the Elgato intermediate CA

```bash
openssl x509 -req -in client.csr \
  -CA "$PKI/intermediate.crt.pem" \
  -CAkey "$PKI/intermediate.key.pem" \
  -CAcreateserial -CAserial ./intermediate.srl \
  -out client.crt.pem \
  -days 3650 -sha256
```

5. Build the certificate chain

```bash
cat client.crt.pem "$PKI/intermediate.crt.pem" > client-chain.pem
```

6. Verify everything looks correct

```bash
openssl verify -CAfile <(cat "$PKI/intermediate.crt.pem" "$PKI/root.crt.pem") client.crt.pem
# Should output: client.crt.pem: OK
```

7. Copy the files to the integration's certs directory

```bash
cp client-chain.pem client.key /path/to/homeassistant/custom_components/elgato_mk2/certs/
```

Replace `/path/to/homeassistant` with the path to your HA config directory (commonly `~/.homeassistant`).

### Result

You should now have two files in the `certs/` folder:

| File | Description |
|------|-------------|
| `client-chain.pem` | Your client certificate followed by the Elgato intermediate CA |
| `client.key` | The private key matching your client certificate |

The other files produced during these steps (`client.csr`, `client.crt.pem`, `intermediate.srl`) are not needed by the integration and can be discarded.
