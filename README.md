<picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/banner-dark.svg"><img src=".github/assets/banner-light.svg" width="100%" alt="Vehicle Expense Tracking: what your vehicles cost, and how much fuel they use"></picture>

A web app that keeps the expenses of your vehicles in one place: fuel, maintenance, insurance, inspection, tyres and washing. It runs on your own computer, and the data stays in your own SQL Server. Built with Blazor (.NET 8) and Entity Framework Core. The interface is in Turkish.

## What it does

- **Several vehicles.** Add as many as you want, with their plate, model, fuel type and kilometres.
- **Expenses.** Log them for each vehicle, and filter them by type, date and amount.
- **Fuel consumption.** L/100km for each fill, from the litres and the kilometres you enter.
- **Reports.** Costs by month, by type, by vehicle and by year.
- **Comparison.** Two vehicles side by side, with the cost per kilometre and the more economical one marked.

## Run it

You need the [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0) and SQL Server. LocalDB, which usually comes with Visual Studio, works without any changes.

```sh
git clone https://github.com/Muhammededgn/Vehicle-Expense-Tracking-WebApp.git
cd "Vehicle-Expense-Tracking-WebApp/Vehicle Expense Tracking Web App"

dotnet tool install --global dotnet-ef   # only once
dotnet ef database update                # creates the database and its tables
dotnet run
```

Then open the address shown in the console, `http://localhost:5098` by default. In Visual Studio, you can run `Update-Database` in the Package Manager Console instead of the `dotnet ef` commands.

To use another SQL Server, such as Express, change the connection string in `appsettings.json`:

```json
"ConnectionStrings": {
  "DatabaseBaglantisi": "Server=YOUR_SERVER;Database=VehicleExpenseTracking;Trusted_Connection=True;TrustServerCertificate=True;"
}
```

## How fuel consumption is calculated

Each fill is compared with the one before it:

```
L/100km = litres filled / kilometres since the previous fill × 100
```

So the first fill has no value, and the result is only right if you fill the tank to the same level and enter the kilometres each time.

## Contributing

Pull requests are welcome. For a large change, please open an issue first.
