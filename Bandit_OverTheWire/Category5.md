# CATEGORY 05: REMOTE AUTHENTICATION & SECURE NETWORK COMMUNICATION

**Levels:** Bandit 13–16 (Levels 13 → 14 through 16 → 17)

### 1. Introduction & Objective

The objective of this category was to understand how remote systems authenticate users, how applications communicate through network ports, and how encryption protects information exchanged between systems.

### 2. The Journey: Communicating Beyond My Environment

Imagine that after becoming familiar with a facility, you are given permission to communicate with other departments and services within it.

However, simply knowing where a service is located is not enough. You need to establish your identity, understand how to communicate with the service, and determine whether the communication channel is protected.

This was the next stage of my Bandit journey.

I encountered authentication using SSH private keys rather than passwords. I then explored how network services receive information through specific ports, first through an ordinary TCP connection and subsequently through an encrypted SSL/TLS connection.

Finally, I learned about identifying available network services and distinguishing between services that support encrypted communication and those that do not.

### 3. Level-by-Level Progression

| Level Transition | Challenge / Learning Focus |
|---|---|
| 13 → 14 | Using a provided SSH private key to authenticate as another user instead of relying on a password. |
| 14 → 15 | Communicating with a local network service through TCP port 30000 and submitting information to it. |
| 15 → 16 | Communicating with a local service through port 30001 using SSL/TLS encryption. |
| 16 → 17 | Identifying available services within a specified local port range and distinguishing SSL-enabled services from non-SSL services. |

### 4. Concepts Learned

- SSH key-based authentication.
- Public and private key concepts.
- Secure handling of private keys.
- TCP communication.
- IP addresses and port numbers.
- Localhost and local network services.
- Client-server communication.
- SSL/TLS encryption.
- Identifying available network services.
- Differences between encrypted and unencrypted communication.

### 5. Commands & Their Functions

| Command / Tool | Function |
|---|---|
| `ssh` | Establishes secure remote connections. |
| `ssh -i` | Specifies a private key for SSH authentication. |
| `chmod` | Changes file permissions. |
| `nc` (Netcat) | Reads from and writes to network connections using TCP or UDP. |
| `ncat` | A network utility that supports connections, including SSL/TLS options. |
| `openssl` | Provides tools for cryptographic operations and secure connections. |
| `openssl s_client` | Establishes and examines SSL/TLS connections to a server. |
| `nmap` | Identifies hosts and network services in authorised environments. |

**Important technical concepts:**

- **SSH:** A protocol used for secure remote access.
- **Private key:** A confidential authentication credential that must be protected.
- **TCP:** A transport protocol that provides reliable, ordered communication.
- **Port:** A logical communication endpoint used by network services.
- **Localhost:** Refers to the local machine, commonly represented by `127.0.0.1`.
- **SSL/TLS:** Cryptographic protocols used to protect communication. TLS is the modern successor to SSL.

### 6. Security Practice

Practised authentication using SSH keys, communicating with network services, understanding differences between ordinary TCP and encrypted connections, and identifying available services within the authorised Bandit environment.

### 7. Outcome

Successfully completed four level transitions, gaining practical familiarity with key-based authentication, network communication, port-based services, and encrypted connections.

### 8. Key Takeaway

Communication between systems requires more than establishing a connection. Authentication verifies identity, ports provide access to specific services, and encryption helps protect information exchanged across communication channels.

Understanding these mechanisms is fundamental to securing remote access and network services.

### 9. Defensive Security Perspective

**Potential weakness:** Exposed network services, poorly protected private keys, weak authentication practices, or communication channels that transmit sensitive information without adequate encryption.

**Possible evidence:** Authentication logs, network connection records, service activity, and unexpected connection attempts.

**Detection:** Monitor authentication events, review exposed services, and investigate unusual network connections.

**Prevention:** Protect private keys, enforce appropriate authentication controls, minimise unnecessary exposed services, and use modern encrypted communication protocols.

### 10. Lab Reference

The exercises were completed using the official OverTheWire Bandit environment.

Official resource: https://overthewire.org/wargames/bandit/
