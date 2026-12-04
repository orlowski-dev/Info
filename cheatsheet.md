# Instalacja generatora

```bash
dotnet tool install --global dotnet-aspnet-codegenerator
export PATH="$PATH:$HOME/.dotnet/tools"
```

```bash
# Instalacja wymaganych pakietów
dotnet add package Microsoft.VisualStudio.Web.CodeGeneration.Design
dotnet add package Microsoft.EntityFrameworkCore.Sqlite
```

# Generowanie kontrolera MVC wraz z widokami

```bash
dotnet aspnet-codegenerator controller \
    -name CategoriesController \
    -m Info.Models.Category \
    -dc Info.Data.ApplicationDbContext \
    --relativeFolderPath Controllers \
    --useDefaultLayout \
    --referenceScriptLibraries \
    --databaseProvider sqlite
```
