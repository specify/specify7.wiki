# Specify 6 Remote Access Procedure

This guide explains how to securely connect your Specify 6 client to a Specify Cloud database via an SSH tunnel.

---

## 1. Generate an SSH Key Pair

Each machine connecting to the server needs an SSH key pair.

### Linux & macOS

1. Check for an existing key in `~/.ssh/id_rsa.pub`.  
2. If missing, generate a new key:
   ```bash
   ssh-keygen -t rsa -b 4096
   ```
3. Your public key is at `~/.ssh/id_rsa.pub`.

### Windows (PuTTY)

1. Download `putty.exe` & `puttygen.exe` from the PuTTY download site.  
2. Run `puttygen.exe` → **Generate** → move your mouse to build entropy.  
3. Click **Save public key** and **Save private key**.  
4. Click the link below to open your mail client, attach your public key file, and send:

   [[Email SSH Public Key to Specify Support](mailto:support@specifysoftware.org?subject=Key%20for%20SSH%20Portal&body=Hello%20Specify%20Support%2C%0A%0APlease%20find%20attached%20my%20SSH%20public%20key%20for%20the%20Specify%20Cloud%20SSH%20portal.%0A%0AThank%20you%2C%0A%5BYour%20Name%5D)](mailto:support@specifysoftware.org?subject=Key%20for%20SSH%20Portal&body=Hello%20Specify%20Support%2C%0A%0APlease%20find%20attached%20my%20SSH%20public%20key%20for%20the%20Specify%20Cloud%20SSH%20portal.%0A%0AThank%20you%2C%0A%5BYour%20Name%5D)

---

## 2. We Add Your SSH User

Once we receive your public key(s), we’ll create a restricted SSH user for your institution—key‐only access, no passwords.

---

## 3. Open the SSH Tunnel

Choose your region from the table below:

| Region        | Hosting Provider | SSH Host                       | MySQL Host                                                                      |
|:--------------|:-----------------|:-------------------------------|:--------------------------------------------------------------------------------|
| Brazil        | AWS              | [br-specify7-1.specifycloud.org](http://br-specify7-1.specifycloud.org/) | [specifycloud-br-db-1.clmkkcguo8ik.sa](http://specifycloud-br-db-1.clmkkcguo8ik.sa/)-[east-1.rds.amazonaws.com](http://east-1.rds.amazonaws.com/)                  |
| Canada        | AWS              | [ca-specify7-1.specifycloud.org](http://ca-specify7-1.specifycloud.org/) | [specify-clouds-ca-db-1.coenjfqk3hry.ca](http://specify-clouds-ca-db-1.coenjfqk3hry.ca/)-[central-1.rds.amazonaws.com](http://central-1.rds.amazonaws.com/)             |
| Europe        | AWS              | [eu-specify7-1.specifycloud.org](http://eu-specify7-1.specifycloud.org/) | [specify-cloud-eu-db-1.cl0zinojztud.eu](http://specify-cloud-eu-db-1.cl0zinojztud.eu/)-[west-3.rds.amazonaws.com](http://west-3.rds.amazonaws.com/)                 |
| Israel        | AWS              | [il-specify7-1.specifycloud.org](http://il-specify7-1.specifycloud.org/) | [specifycloud-il-db-2.c2fi1i2irwuc.il](http://specifycloud-il-db-2.c2fi1i2irwuc.il/)-[central-1.rds.amazonaws.com](http://central-1.rds.amazonaws.com/)               |
| North America | AWS              | [na-specify7-1.specifycloud.org](http://na-specify7-1.specifycloud.org/) | [specify-cloud-na-db-1.cqvncffkwz9t.us](http://specify-cloud-na-db-1.cqvncffkwz9t.us/)-[east-1.rds.amazonaws.com](http://east-1.rds.amazonaws.com/) (aka 172.31.96.36) |
| Switzerland   | Exoscale         | [swiss-specify7-1.specifycloud.org](http://swiss-specify7-1.specifycloud.org/) | mariadb                                                                       |

> **Note**: For EU or Canada, choose that row instead of North America.

### 3.1 Linux & macOS

```bash
ssh -N -L 3307:<MySQL Host>:3306 <SSH user>@<SSH Host>
```

Example (North America):

```bash
ssh -N -L 3307:specify-cloud-na-db-1.cqvncffkwz9t.us-east-1.rds.amazonaws.com:3306 demo@na-specify7-1.specifycloud.org
```

-  `-N`: no remote command  
-  `-L`: local port forwarding  
-  Tunnel stays open until you press **Ctrl+C**.

### 3.2 Windows (PuTTY Shortcut)

1. Create a shortcut to `putty.exe`.  
2. Right-click → **Properties** → append to **Target**:
   ```
   -ssh -i C:\path\to\your_private_key.ppk <SSH user>@<SSH Host> -L 3307:<MySQL Host>:3306 -N
   ```
3. Apply → double-click the shortcut to open the tunnel.  
4. Close the PuTTY window to terminate the tunnel.

---

## 4. Configure Specify 6

### 4.1 Obtain an Encrypted Master Key

1. In Specify 7, click your user name → **Generate Master Key**.  
2. Enter your password.  
3. Copy the generated key.

### 4.2 Login via Specify 6

1. In the Specify 6 login dialog, click **More Information**.  
2. Enter:
   - **Username**: (same as Specify 7)  
   - **Password**: (same as Specify 7)  
   - **Database**: as provided by support  
   - **Server**: `127.0.0.1`  
   - **Port**: `3307`  
3. Click **Configure Master Key** → _Encryption key stored in local preferences_.  
4. Paste your master key into **Encrypted Username / Password** (use the clipboard button).  
5. Click **OK** and log in.