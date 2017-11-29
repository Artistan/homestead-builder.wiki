### make your own image!
[![GitHub release](https://img.shields.io/github/release/Artistan/homstead-builder.svg)](https://github.com/Artistan/homstead-builder/releases)

Create your own image quickly by just checking out this repo and running

Suggestions welcome!

## Install
```bash
# requires git and packer
brew install packer git

# clone this repository
git clone https://github.com/Artistan/homestead-builder.git ~/homestead-builder
cd ~/homestead-builder

# run a build for a new image. (auto clones repos) Forces both boxes to build
./homestead.image.sh [optional custom-repo/folder]
```

####updated to allow just rebuilding one of the boxes
```bash
# run a build for a new image. (auto clones repos) Forces both boxes to build
./homestead.image.sh [optional custom-repo/folder]

# build settler / homestead box and use existing bento box if it is there
./build.settler.sh [optional custom-repo/folder]

# bento - just build your bento box again.
./build.bento.sh

# custom-repo/folder must contain the build.sh script
# example: artistan/virtualbox-elastic-plus
```

## Where to customize

If the git repos are already downloaded, you can customize the scripts and then run the builds again.

#### Base Image
bento/ubuntu/ubuntu-16.04-amd64.json
```json
  "variables": {
    "cpus": "1",
    "disk_size": "60960",
    "http_proxy": "{{env `http_proxy`}}",
    "https_proxy": "{{env `https_proxy`}}",
    "hyperv_generation": "2",
    "hyperv_switch": "{{env `hyperv_switch`}}",
    "memory": "1024",
    "no_proxy": "{{env `no_proxy`}}",
  }
```

#### Homestead Image
settler/virtualbox/Vagrantfile
```
Vagrant.configure(VAGRANTFILE_API_VERSION) do |config|
  # Configure The Box
  config.vm.box = 'custom-homestead'
  config.vm.hostname = 'homestead'

  # Don't Replace The Default Key https://github.com/mitchellh/vagrant/pull/4707
  config.ssh.insert_key = false

  config.vm.provider :virtualbox do |vb|
    vb.customize ['modifyvm', :id, '--memory', '2048']
    vb.customize ['modifyvm', :id, '--natdnsproxy1', 'on']
    vb.customize ['modifyvm', :id, '--natdnshostresolver1', 'on']
  end

  # Configure Port Forwarding
  config.vm.network 'forwarded_port', guest: 80, host: 8000, auto_correct: true
  config.vm.network 'forwarded_port', guest: 3306, host: 33060, auto_correct: true
  config.vm.network 'forwarded_port', guest: 5432, host: 54320, auto_correct: true
  config.vm.network 'forwarded_port', guest: 35729, host: 35729, auto_correct: true

  config.vm.synced_folder './', '/vagrant', disabled: true

  # Run The Base Provisioning Script
  config.vm.provision 'shell', path: '../scripts/update.sh'
  config.vm.provision :reload
  config.vm.provision 'shell', path: '../scripts/provision.sh'
end
```
and many more places, explore!!

## Contributing
We'd love you to contribute to Brew Cooler. Fork the repo and do a pull request.

## Who Are You?
Homestead Builders's lead maintainer is [Charles Peterson](https://github.com/Artistan).

## License
Code is under the MIT.


# Help

Remote hosted images for team

_make a local copy from remote source and force it to override the exist box if it exists._
` ##  vagrant box add --force custom-homestead "http://domain.com/homestead/custom/virtualbox.box" ;;`

Homestead.yaml
```
---
name: "Chuck-Dev"
ip: "192.168.10.10"
memory: 1028
cpus: 1
provider: virtualbox
box: "artistan/virtualbox-elastic-plus"
version: ">= 0"

authorize: ~/.ssh/id_rsa.pub

keys:
    - ~/.ssh/id_rsa

folders:
    - map: ~/PhpstormProjects
      to: /home/vagrant/Code
      type: "nfs"

sites:
    - map: homestead.campnative.com
      to: /home/vagrant/Code/camp-native/camp-app/public
      schedule: false
    - map: estools.chuck.dev
      to: /home/vagrant/Code/chuck.web/vhosts/estools/public
      schedule: true
    - map: lnk.chuck.dev
      to: /home/vagrant/Code/chuck.web/vhosts/lnk/public
      schedule: false
    - map: crawl.chuck.dev
      to: /home/vagrant/Code/chuck.web/vhosts/crawler/public
      schedule: false
    - map: redis.chuck.dev
      to: /home/vagrant/Code/chuck.web/vhosts/phpredmin/public
      schedule: false
    - map: transfers.cp.benint.net
      to: /home/vagrant/Code/billing/www
      schedule: false
    - map: ontime.chuck.dev
      to: /home/vagrant/Code/github-ontime/public
      schedule: true
databases:
    - homestead
    - campnative_api

# blackfire:
#     - id: foo
#       token: bar
#       client-id: foo
#       client-token: bar

# ports:
#     - send: 50000
#       to: 5000
#     - send: 7777
#       to: 777
#       protocol: udp

```


