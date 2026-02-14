Install AWS CLI di server 

Cek Versi :

```
aws --version
```

Set credential pakai profile

```
aws configure --profile contabo
```

Tes list bucket:

```
aws s3 ls --endpoint-url https://sin1.contabostorage.com --profile contabo
```

Kalau mau lihat isi bucket tertentu:

```
aws s3 ls s3://jagoankodecloud --endpoint-url https://sin1.contabostorage.com --profile contabo
```

Hapus “folder” (prefix) :

```
aws s3 rm s3://jagoankodecloud/ganetrepvblic_bcp_s3/nama_folder/nama_sub_folder/ \
  --recursive \
  --endpoint-url https://sin1.contabostorage.com --profile contabo
```
