# daily-summary-energy-LAB-
# lab 1 NAME: ALI WAHAB , REG: 24jzele0589
report_date = date(2026, 12, 10)       # date
average_load_power_kw = 1.8             # float
operating_hours = 6                     # int
solar_energy_kwh = 4.2                  # float
grid_energy_kwh = 6.6                   # float
tariff_pkr_per_kwh = 52.75              # float
load_status = True                      # bool

total_load_energy_kwh = average_load_power_kw * operating_hours
grid_cost_pkr = grid_energy_kwh * tariff_pkr_per_kwh
solar_share_percent = solar_energy_kwh / total_load_energy_kwh * 100

print("Daily Energy Summary")
print(f"Date: {report_date.isoformat()}")
print(f"Load status: {'On' if load_status else 'Off'}")
print(f"Average load power: {average_load_power_kw:.2f} kW")
print(f"Operating time: {operating_hours} hours")
print(f"Total load energy: {total_load_energy_kwh:.2f} kWh")
print(f"Solar energy: {solar_energy_kwh:.2f} kWh")
print(f"Grid energy: {grid_energy_kwh:.2f} kWh")
print(f"Grid tariff: PKR {tariff_pkr_per_kwh:.2f}/kWh")
print(f"Grid cost: PKR {grid_cost_pkr:.2f}")
print(f"Demand supplied by solar: {solar_share_percent:.2f}%")
