# LOCAL

## Migration
```
go run -mod=mod ent/migrate/main.go <name>
```

## Apply Migration Files
```
atlas migrate apply \
  --dir "file://ent/migrate/migrations" \
  --url "mysql://root@localhost:3306/todo"
```