# Ledger: Setup

## Requirements
- Go compiler (>=1.12) for Go version
- Crystal compiler for Crystal version
- Basic shell knowledge
- Optional: CSV bank exports

---

## Compiling in Go

1. Clone repository:  
```
git clone https://github.com/pedroalbanese/ledger.git  
cd ledger
```

2. Compile the program:  
```
go build -o ledger cmd/ledger/main.go cmd/ledger/print.go  
go build -o limport cmd/limport/main.go cmd/limport/print.go  
go build -o equity cmd/equity/main.go cmd/equity/print.go
go build -o llint cmd/llint/main.go cmd/llint/print.go
```

3. Run Ledger:  
```
./ledger -f Journal.txt bal
```
---

## Compiling in Crystal  

1. Clone repository: 
``` 
git clone https://github.com/pedroalbanese/ledger.git  
cd legder
```

2. Compile with Crystal: 
``` 
crystal build crystal/ledger.cr -o ledger  
crystal build crystal/limport.cr -o limport  
crystal build crystal/equity.cr -o equity
crystal build crystal/llint.cr -o llint
```

3. Run Ledger:  
```
./ledger -f Journal.txt bal
```
---

## Optional Tools  
- limport – convert CSV to Ledger format
- Equity tool – archive past transactions

---

## Notes
- Ledger is portable; no installer required
- Users must understand basic shell commands to use the interface
- All functionality is in the compiled binary