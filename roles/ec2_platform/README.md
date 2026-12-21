molecule.ec2_platform
=========

Create an Amazon EC2-based test platform for Molecule.

This role is intended to be used via the `molecule.platform` role that is included with this collection, and should not be referenced directly in a playbook.

Configuration is done via the `platforms` section of the `molecule.yml` file in your Molecule scenario directory.

Required configuration options are:

- `name`: The name of the platform (string)
- `type`: `ec2`
- `image`: The AMI ID to use for the instance (string)
- `region`: The AWS region to deploy the instance in (string)
- `vpc_id`: The VPC ID to deploy the instance in (string)
- `vpc_subnet_id`: The VPC subnet ID to deploy the instance in (string)

Optional configuration options are:

- `assign_public_ip`: Whether or not to assign a public IP to the instance (boolean)
- `aws_profile`: The AWS profile to use for authentication (string)
- `boot_wait_seconds`: The number of seconds to wait for the instance to boot (integer)
- `instance_type`: The instance type to use for the instance (string)
- `key_inject_method`: The method to use for injecting the SSH key into the instance ("cloud-init"/"ec2")
- `key_name`: The name of the SSH key pair to use for the instance (string)
- `private_key_path`: The path to the private key file for the SSH key pair (string)
- `public_key_path`: The path to the public key file for the SSH key pair (string)
- `security_group_name`: The name of the security group to use for the instance (string)
- `security_group_description`: The description of the security group to use for the instance (string)
- `security_group_rules`: A list of security group rules to apply to the instance (list of dicts)
- `security_group_rules_egress`: A list of security group egress rules to apply to the instance (list of dicts)
- `ssh_user`: The SSH user to use for connecting to the instance (string)
- `ssh_port`: The SSH port to use for connecting to the instance (integer)
- `cloud_config`: The cloud-config data to use for the instance (dictionary)
- `image_name`: The name of the image to use for the instance (string)
- `image_owner`: The owner of the image to use for the instance (string)
- `security_groups`: A list of security group names to apply to the instance (list of strings)
- `tags`: A dictionary of tags to apply to the instance (dictionary)
- `ebs_volumes`: A list of EBS block device mappings to attach to the instance (list of dicts)
- `volumes`: Deprecated alias for `ebs_volumes`. Molecule >= 26.8.0 validates `platforms[].volumes`
  as a list of strings (Docker bind mounts), so new configuration should use `ebs_volumes`.

Requirements
------------

**Python Modules**
- `boto3`

## AWS Configuration

These tests require an AWS account with the following or similar permissions:

<details>
<summary>AWS AIM permissions policy</summary>

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "ec2:RunInstances",
                "ec2:DescribeInstances",
                "ec2:DescribeInstanceStatus",
                "ec2:DescribeSubnets",
                "ec2:CreateSecurityGroup",
                "ec2:DescribeSecurityGroups",
                "ec2:CreateTags",
                "ec2:DescribeTags"
            ],
            "Resource": "*"
        },
        {
            "Effect": "Allow",
            "Action": [
                "ec2:TerminateInstances",
                "ec2:StopInstances",
                "ec2:StartInstances",
                "ec2:RebootInstances",
                "ec2:DescribeInstanceAttribute",
                "ec2:ModifyInstanceAttribute"
            ],
            "Resource": "arn:aws:ec2:*:*:instance/*",
            "Condition": {
                "StringLike": {
                    "ec2:ResourceTag/Name": "molecule*"
                }
            }
        },
        {
            "Effect": "Allow",
            "Action": [
                "ec2:DeleteSecurityGroup",
                "ec2:AuthorizeSecurityGroupIngress",
                "ec2:AuthorizeSecurityGroupEgress",
                "ec2:RevokeSecurityGroupIngress",
                "ec2:RevokeSecurityGroupEgress",
                "ec2:ModifySecurityGroupRules"
            ],
            "Resource": "arn:aws:ec2:*:*:security-group/*",
            "Condition": {
                "StringLike": {
                    "ec2:ResourceTag/Name": "molecule*"
                }
            }
        },
        {
            "Effect": "Allow",
            "Action": [
                "ec2:DeleteTags"
            ],
            "Resource": [
                "arn:aws:ec2:*:*:instance/*",
                "arn:aws:ec2:*:*:security-group/*"
            ],
            "Condition": {
                "StringLike": {
                    "ec2:ResourceTag/Name": "molecule*"
                }
            }
        }
    ]
}
```

</details>

Role Variables
--------------

The role takes AWS credentials from the environment. Use short-lived ones instead of storing IAM user keys:

- **Locally:** run `aws sso login`, then set `AWS_PROFILE` or the platform's `aws_profile`.
- **GitHub Actions:** assume an IAM role through OIDC with [`aws-actions/configure-aws-credentials`](https://github.com/aws-actions/configure-aws-credentials). It exports `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` and `AWS_SESSION_TOKEN`, which the role picks up. The session must outlast the whole scenario, or `destroy` fails and leaves instances running.

```yaml
permissions:
  contents: read
  id-token: write

steps:
  - uses: aws-actions/configure-aws-credentials@v6
    with:
      role-to-assume: arn:aws:iam::123456789012:role/molecule-ci
      role-duration-seconds: 7200
      aws-region: us-west-2
```

Full role configuration options are available in the [defaults/main.yml](defaults/main.yml) file.

Dependencies
------------

**Collections**
- `amazon.aws`

Example Playbook
----------------

This role is intended to be used via the `molecule.platform` role that is included with this collection, and should not be referenced directly in a playbook.

Configuration is done via the `platforms` section of the `molecule.yml` file in your Molecule scenario directory.

```yaml
platforms:
  - name: ec2-rockylinux9
    type: ec2
    image: "ami-067daee80a6d36ac0"
    instance_type: "t3.micro"
    region: "us-east-2"
    vpc_id: "vpc-12345678"
    vpc_subnet_id: "subnet-12345678"
```

To utilize this role, use the `platform` role that is included with this collection in your `create.yml` playbook!

```yaml
- name: Create
  hosts: localhost
  gather_facts: false
  tasks:
    - name: Create platform(s)
      ansible.builtin.include_role:
        name: influxdata.molecule.platform

# We want to avoid errors like "Failed to create temporary directory"
- name: Validate that inventory was refreshed
  hosts: molecule
  gather_facts: false
  tasks:
    - name: Check uname
      ansible.builtin.raw: uname -a
      register: result
      changed_when: false

    - name: Display uname info
      ansible.builtin.debug:
        msg: "{{ result.stdout }}"

```


License
-------

MIT

Author Information
------------------

- InfluxData

