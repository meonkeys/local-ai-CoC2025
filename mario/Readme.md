# mario system provisioner

Your software companion for the book [Steadfast Self-Hosting: Rapid-Rise Personal Cloud](https://selfhostbook.com).

## Prerequisites

* [Bash](https://www.gnu.org/software/bash/) version 5 or later
* [Ansible](https://www.ansible.com/) core at least the `minimumAnsibleCoreVersion` value in `ansible/provision.sh`
* 🏠 admin computer: anything supporting Bash and Ansible
* 🚀 server: 64-bit Ubuntu 24.04 LTS

## Optional (but helpful) dependencies

* decent/recent versions of GNU `grep`, `sed`, `sort`, and `head`

## Quick start

1. `cd ansible`
1. `./provision.sh`
1. Follow prompts.

Check out the mario chapter in the book for further instructions.

## Copyright and license

Copyright ©2023-2025 [Adam Monsen](https://adammonsen.com)

[GNU Affero General Public License](https://www.gnu.org/licenses/agpl-3.0.html) as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version. See `COPYING`.

## Fix for US/Pacific timezone error

If `timedatectl set-timezone` fails during `provision.sh`, you may be using an invalid timezone. I've specifically seen `US/Pacific` fail. If that's your timezone, use `America/Los_Angeles` instead. I believe these timezone names recently changed.

## Missing advanced Ansible version checks on macOS

Help wanted improving `provision.sh` for macOS and Windows users.
