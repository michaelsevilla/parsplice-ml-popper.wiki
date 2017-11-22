Each change record in the Lustre trace is:

```
index    type    type              date       flag TargetFileID               ParentFileID
26670674 14SATTR 21:49:29.85983151 2016.03.17 0x0e t=[0x20a3a14e3:0x298c:0x0] p=[0x20a3a0fae:0x97df:0x0]
```

The FileID is a cluster wide unique identifier of a file/object (stripe)

```
seq         oid    ver
0x20a3a14e3:0x298c:0x0
```

where FileID fields are:
- `seq`: unit of migration (which server stores data)
- `oid`: number within sequence
- `ver`: not used

So unique `seq:oid:ver` are unique files.