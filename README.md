# ctrdac-analysis

## ctrdac setup with webhook

Stop docker (that kills containerd with the same shot):

```
systemctl stop docker
```

Restart containerd yourself:

```
containerd --config /etc/containerd/config.toml --log-level info
```

Start `opa`:

```
opa run --server policies/example.rego
```

Start `ctrdac`:

```
./ctrdac -proxy-listener-socket /tmp/ctrdac.sock -validating-webhook http://localhost:8181 -containerd-socket /var/run/containerd/containerd.sock
```

And restart dockerd pointing to `ctrdac`:

```
dockerd --containerd /tmp/ctrdac.sock
```
