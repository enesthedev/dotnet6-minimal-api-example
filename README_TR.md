<p align="right"><a href="https://github.com/enesthedev/dotnet6-minimal-api-example/blob/master/README.md" title="View this page in English" target="_blank">English</a></p>

<p align="center">
  <img src=".github/assets/logo.svg" alt="Pizza Store logosu" width="160">
</p>

<h1 align="center">Pizza Store API</h1>

<p align="center">
  Microsoft Learn .NET 6 eğitim yolundan bir .NET 6 minimal API örneği.
</p>

<p align="center">
  <a href="#gereksinimler">Gereksinimler</a> ·
  <a href="#başlarken">Başlarken</a> ·
  <a href="#uç-noktalar">Uç noktalar</a> ·
  <a href="#mimari">Mimari</a>
</p>

Bu proje, Microsoft Learn .NET 6 eğitimindeki bir modülün sonucudur. ASP.NET Core minimal API ile yazılmış, Swagger ile belgelenmiş küçük bir pizza CRUD API'sidir. Pizzalar bellekteki bir listede tutulur; uygulama her yeniden başladığında üç örnek pizza geri gelir ve yaptığınız değişiklikler silinir.

## Özellikler

- **Minimal API.** Tüm yollar `Program.cs` içinde `MapGet`, `MapPost`, `MapPut` ve `MapDelete` ile tanımlanır. Controller yoktur.
- **Pizza CRUD.** `Id` ve `Name` alanlarına sahip pizzaları listeleyin, görüntüleyin, ekleyin, güncelleyin ve silin.
- **Swagger UI.** "Pizza Store API v1" OpenAPI belgesi Swashbuckle ile üretilir.
- **Bellek içi veri.** `DB.cs`, üç pizzayla başlayan statik bir liste tutar. Veritabanı yoktur.

## Gereksinimler

| Araç | Sürüm |
|---|---|
| .NET SDK | 6.0 (`net6.0`) |
| Swashbuckle.AspNetCore | 6.2.3, `dotnet restore` ile yüklenir |
| Editör | C# geliştirmeye uygun herhangi bir IDE |

## Başlarken

```bash
git clone https://github.com/enesthedev/dotnet6-minimal-api-example.git
cd dotnet6-minimal-api-example
dotnet run
```

`PizzaStore` başlatma profili API'yi şu adreslerde açar:

- `https://localhost:7050`
- `http://localhost:5274`

Swagger arayüzü için `https://localhost:7050/swagger` adresini açın. OpenAPI belgesi `/swagger/v1/swagger.json` adresindedir.

## Uç noktalar

| Metot | Yol | Gövde | Dönüş |
|---|---|---|---|
| `GET` | `/` | | `Hello World!` |
| `GET` | `/pizzas` | | Tüm pizzalar |
| `GET` | `/pizzas/{id}` | | Bu `id` ile eşleşen pizza, yoksa `null` |
| `POST` | `/pizzas` | Pizza JSON | Eklenen pizza |
| `PUT` | `/pizzas` | Pizza JSON | `id` ile eşleşen, güncellenmiş pizza |
| `DELETE` | `/pizzas/{id}` | | Boş yanıt |

Bir pizza şöyle görünür:

```json
{ "id": 4, "name": "Margherita" }
```

## Mimari

Projenin genel mimarisi:

![Genel mimari](https://user-images.githubusercontent.com/16338242/198822571-2f8e0758-ef67-445e-b429-8e20ce0cd4ac.png)
