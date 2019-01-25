## Fedora/CentOS 7

```bash
cat > /etc/yum.repos.d/fury-machsix.repo <<EOF
[fury-machsix]
name=Gemfury Repo for Machsix
baseurl=https://yum.fury.io/machsix/
enabled=1
gpgcheck=0
EOF

yum makecache
yum install --disablerepo="*" --enablerepo="fury-machsix" -y miniflux
```
