## Helpful commands to manipulate and verify key pairs

1. To get the public key from a pem file:
    ```
    ssh-keygen -f private.pem -y > public.pub
    ```
    See [ssh - How do I get the public key of a pem file? - Stack Overflow](https://stackoverflow.com/questions/38401719/how-do-i-get-the-public-key-of-a-pem-file)

1. How to get the private key from a pem file?  
   Answer: The .pem file _is_ the private key, and one that `ssh` can use directly!

1. To verify your key pair's fingerprint, for a key that was created on AWS:  
    <tt>openssl pkcs8 -in _path_to_private_key_ -inform PEM -outform DER -topk8 -nocrypt | openssl sha1 -c</tt>  
    See https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-key-pairs.html#verify-key-pair-fingerprints for more information
    including commands for key pairs that were generated elsewhere.

### Converting an SSH2 Public Key to OpenSSH format

```bash
ssh-keygen -i -f john-doe-public-1-SSH2.pub
```

### AWS CLI commands for getting EC2 public keys

```bash
# List all existing keys
aws ec2 describe-key-pairs

# Quick way to generate entries for appending to ~/.ssh/authorized_keys on target EC2 instance
aws ec2 describe-key-pairs --include-public-key --key-names john-doe-public jane-doe-public-1 | jq -r '.KeyPairs.[].PublicKey'
```

### Miscellaneous (no longer used...)

1. To remove passphrase from an existing SSH key:
    ```bash
    ssh-genkey -p
    ```
    See [unix - How do I remove the passphrase for the SSH key without having to create a new key? - Stack Overflow](https://stackoverflow.com/questions/112396/how-do-i-remove-the-passphrase-for-the-ssh-key-without-having-to-create-a-new-ke)

1. To convert SSH private key to PuTTY private key:
    ```bash
    puttygen NAME-id_rsa -o NAME-id_rsa.ppk -O private --ppk-param version=2
    ```
