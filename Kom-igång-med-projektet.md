## Kom igång med projektet

### Klona repot
```
git clone https://github.com/2dv612-team-one/ParkingSpot
```

### Checka ut en egen branch av koden
```
git checkout -b <branch_name>
```

### Lägg till nya filer och mappar till Gits index
```
git add folder/file
git status (Du bör nu se att filerna ligger under "Changes to be commited")
```

### Committa dina ändringar
*Meddelandet du skriver kommer synas i historiken*.
```
git commit -m "En förklarande text"
git log (Här bör du se din commit och andra commits om det finns några)
```

### Pusha dina ändringar till vårt gemensama repo
```
// ToDo
```

## Git-kommandon
### Kolla status i ditt lokala repo
```
git status
```

### Lägg till nya filer och mappar till Gits index
```
git add path/to/file
git add . (Lägger till alla filer)
git add -A (Lägger till alla filer samt raderar filer och du tagit bort något)
```

### Committa en ändring
```
git commit -m "En förklarande text"
```

### Pusha ändringar
```
git push
```

### Pusha till en specifik branch
```
git push origin <branch_name>
```

### Historik över commits
```
git log
```

### Byta branch
```
git checkout master (Checkar ut master-branchen. Dvs. default-branchen)
git checkout <branch_name> (Checkar ut den valda branchen) 
git checkout -b <branch_name> (Skapar en ny branch och checkar ut den)
```