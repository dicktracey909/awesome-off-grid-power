# Awesome Off-Grid Power [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of calculators, references and open-source software for portable power stations, off-grid and backup solar, and battery banks.

This list is for people who build or run their own power: vanlife and RV setups, cabins, home backup and homelab racks. It covers sizing a system from the loads you want to run, picking wire and fuses, the data behind solar estimates, and the open-source software people use to monitor batteries, inverters and chargers (Home Assistant, ESPHome, Victron Venus OS and others). Calculators give estimates; check your design against the equipment manuals and your local electrical code.

## Contents

- [Load and Battery Sizing](#load-and-battery-sizing)
- [Portable Power Stations](#portable-power-stations)
- [Solar Production and Resource Data](#solar-production-and-resource-data)
- [Wiring, Fuses and Voltage Drop](#wiring-fuses-and-voltage-drop)
- [Inverters, Generators and Fuel](#inverters-generators-and-fuel)
- [Batteries](#batteries)
- [Monitoring Platforms](#monitoring-platforms)
- [Home Assistant Integrations](#home-assistant-integrations)
- [ESPHome Components](#esphome-components)
- [Victron Venus OS and VRM](#victron-venus-os-and-vrm)
- [Inverter and Charge Controller Monitoring](#inverter-and-charge-controller-monitoring)
- [Energy Monitoring and Management](#energy-monitoring-and-management)
- [Open-Source BMS and Battery Firmware](#open-source-bms-and-battery-firmware)
- [Outage Safety and Preparedness](#outage-safety-and-preparedness)
- [Books](#books)
- [Videos](#videos)
- [Communities](#communities)

## Load and Battery Sizing

Work out daily watt-hours, battery capacity and runtime from the loads you want to run.

- [GridWright Calculators](https://gridwright.com/calculators) - Free calculators for solar power, battery sizing, inverter, fuse and wire sizing, generators and appliance wattage, plus water and food storage for emergencies.
- [Battery Bank Sizing Calculator](https://gridwright.com/calculators/solar/battery-bank-sizing) - Enter daily watt-hours, days of autonomy and system voltage (12, 24 or 48 V) to get the required amp-hours and kWh. Supports LiFePO4, AGM and lead-acid.
- [Battery Runtime Calculator](https://gridwright.com/calculators/solar/battery-runtime) - How long a LiFePO4, AGM or lead-acid battery will run your devices. Pages for common sizes: [100Ah](https://gridwright.com/calculators/solar/100ah-battery-runtime), [200Ah](https://gridwright.com/calculators/solar/200ah-battery-runtime), [280Ah](https://gridwright.com/calculators/solar/280ah-battery-runtime).
- [Amp Hours to Watt Hours Calculator](https://gridwright.com/calculators/solar/ah-to-wh) - Converts battery capacity from Ah to Wh, with the formula, so batteries of different voltages can be compared.
- [GridWright Appliance Wattage](https://gridwright.com/calculators/power) - Typical running watts for one appliance, with battery runtime, solar and generator sizing for it: [CPAP](https://gridwright.com/calculators/power/cpap-wattage), [mini fridge](https://gridwright.com/calculators/power/mini-fridge-wattage), [chest freezer](https://gridwright.com/calculators/power/chest-freezer-wattage), [well pump](https://gridwright.com/calculators/power/well-pump-wattage), [sump pump](https://gridwright.com/calculators/power/sump-pump-wattage), [space heater](https://gridwright.com/calculators/power/space-heater-wattage), [window AC](https://gridwright.com/calculators/power/window-ac-wattage), [RV air conditioner](https://gridwright.com/calculators/power/rv-air-conditioner-wattage), [oxygen concentrator](https://gridwright.com/calculators/power/oxygen-concentrator-wattage), [pellet stove](https://gridwright.com/calculators/power/pellet-stove-wattage).
- [Battery Bank Sizing Guide](https://gridwright.com/guides/battery-bank-sizing-guide) - Sizing a battery bank for off-grid solar, RVs and home backup: LiFePO4 against lead-acid, 12 V against 48 V systems, and worked examples.
- [Battle Born Battery Calculator](https://battlebornbatteries.com/pages/battery-calculator) - Battery bank size for RV, marine, off-grid and mobile systems from your loads and runtimes. Recommends the maker's own lithium batteries.
- [Renogy Power Needs Calculator](https://www.renogy.com/pages/renogy-calculator) - Estimates appliance energy use by scenario and suggests solar panel, battery and inverter sizes for RV, marine and tiny home systems. From a solar equipment maker.
- [ENERGY STAR Product Finder](https://www.energystar.gov/productfinder/) - US EPA database of certified appliances. Use it to look up the rated energy use of a fridge, freezer or other appliance before sizing for it.
- [UplinkGuide Power Calculator](https://uplinkguide.com/tools/power/) - Estimates daily watt-hours, battery runtime, battery size and solar panel power for satellite dishes, routers and other portable internet equipment.

## Portable Power Stations

All-in-one battery, inverter and charger units, sized by what you plug in.

- [Power Station Guide](https://powerstationguide.com/) - Sizing tool for US portable power stations: list what you want to run and for how long, and it works out the battery size and which EcoFlow, Jackery, Anker SOLIX, BLUETTI and DJI models fit, with live prices.
- [Power Station Sizing by Use](https://powerstationguide.com/portable-power-station-for-home-backup/) - One page per job, with the size needed and hours of runtime on each tracked model: [home backup](https://powerstationguide.com/portable-power-station-for-home-backup/), [CPAP](https://powerstationguide.com/portable-power-station-for-cpap/), [RV](https://powerstationguide.com/portable-power-station-for-rv/), [refrigerator](https://powerstationguide.com/portable-power-station-for-refrigerator/), [sump pump](https://powerstationguide.com/portable-power-station-for-sump-pump/), [Starlink](https://powerstationguide.com/portable-power-station-for-starlink/), [gas furnace](https://powerstationguide.com/portable-power-station-for-gas-furnace/), [camping](https://powerstationguide.com/portable-power-station-for-camping/), [TV](https://powerstationguide.com/portable-power-station-for-tv/), [e-bike](https://powerstationguide.com/portable-power-station-for-ebike/).
- [Price per Watt-Hour Index](https://powerstationguide.com/price-per-wh/) - Every tracked portable power station ranked by today's price per watt-hour of battery, with the lowest price recorded since tracking began.
- [Compare Portable Power Stations](https://powerstationguide.com/compare/) - Pick two or three models and see the makers' specs and today's prices side by side. Brand comparisons: [EcoFlow vs Anker SOLIX](https://powerstationguide.com/ecoflow-vs-anker/), [EcoFlow vs BLUETTI](https://powerstationguide.com/ecoflow-vs-bluetti/), [Jackery vs EcoFlow](https://powerstationguide.com/jackery-vs-ecoflow/), [Jackery vs Anker SOLIX](https://powerstationguide.com/jackery-vs-anker/), [Jackery vs BLUETTI](https://powerstationguide.com/jackery-vs-bluetti/).
- [Portable Power Stations by Size](https://powerstationguide.com/power-stations/) - Models from EcoFlow, Jackery, Anker SOLIX, BLUETTI, DJI, FOSSiBOT and Dabbsson listed by battery size, with the makers' specs and live prices.
- [Refurbished Power Stations](https://powerstationguide.com/refurbished/) - Which brands sell refurbished portable power stations in the US, the warranty each gives, and what each says about battery testing.
- [How Power Station Runtime Is Calculated](https://powerstationguide.com/how-we-calculate-runtime/) - A runtime formula with examples and limits: 82% of rated capacity counted as usable, plus the inverter's own draw, following Jackery's calculator.

## Solar Production and Resource Data

How much energy panels will produce where you are, and which charge controller suits them.

- [Solar Panel Output Calculator](https://gridwright.com/calculators/solar/panel-output) - Expected daily output from solar panels for off-grid and RV systems. Pages for [100W](https://gridwright.com/calculators/solar/100w-panel-output), [200W](https://gridwright.com/calculators/solar/200w-panel-output) and [400W](https://gridwright.com/calculators/solar/400w-panel-output) panels.
- [Solar Charge Time Calculator](https://gridwright.com/calculators/solar/charge-time) - How long solar panels take to charge a LiFePO4, AGM or lead-acid battery.
- [Complete Off-Grid Solar Guide](https://gridwright.com/guides/complete-off-grid-solar-guide) - Panels, batteries, inverters, charge controllers, sizing calculations and costs for an off-grid solar system, from DIY to professional installation.
- [PVGIS](https://re.jrc.ec.europa.eu/pvg_tools/en/) - European Commission tool for solar radiation and PV output by location. Its off-grid tab takes panel power, battery capacity and daily use, and reports how often the battery would be full or empty.
- [PVWatts Calculator](https://pvwatts.nlr.gov/) - Estimates the energy production of a PV system from its location, size and orientation, with a range based on 30 years of weather data. From the US National Laboratory of the Rockies (formerly NREL).
- [NSRDB Viewer](https://nsrdb.nlr.gov/) - Hourly and half-hourly solar radiation and weather data for the United States and a growing set of other locations.
- [Global Solar Atlas](https://globalsolaratlas.info/) - World Bank map of solar resource and PV power potential for any location, free to use.
- [NASA POWER](https://power.larc.nasa.gov/) - Free solar and weather data for any location from NASA satellite observations and models, downloadable in several formats.
- [Victron MPPT Calculator](https://www.victronenergy.com/mppt-calculator) - Checks which Victron MPPT solar charge controllers suit a given panel and string layout, including panel voltage at the lowest expected temperature.
- [System Advisor Model (SAM)](https://sam.nlr.gov/) - Free desktop performance and financial model for renewable energy projects, designed for grid-connected systems. Source on [GitHub](https://github.com/NatLabRockies/SAM) (C++).
- [pvlib python](https://github.com/pvlib/pvlib-python) - Library of documented functions for simulating the performance of PV systems. Python.

## Wiring, Fuses and Voltage Drop

Cable size, fuse size and voltage drop for DC and AC circuits.

- [Wire Gauge Calculator](https://gridwright.com/calculators/power/wire-gauge) - Wire size for 12, 24 or 48 V DC and 120 or 240 V AC, in feet or metres. Gives the AWG size, the metric mm² equivalent and the fuse. Pages by current: [10A](https://gridwright.com/calculators/power/10-amp-wire-gauge), [20A](https://gridwright.com/calculators/power/20-amp-wire-gauge), [30A](https://gridwright.com/calculators/power/30-amp-wire-gauge), [50A](https://gridwright.com/calculators/power/50-amp-wire-gauge), [100A](https://gridwright.com/calculators/power/100-amp-wire-gauge).
- [Voltage Drop Calculator](https://gridwright.com/calculators/power/voltage-drop) - Voltage drop for DC, single-phase and three-phase AC, copper or aluminum. Gives the drop, the voltage at the load, the power lost and the longest run that stays under 3%.
- [Fuse Size Calculator](https://gridwright.com/calculators/power/fuse-size) - Fuse size for a 12 V system, an inverter or a DC circuit, with wire gauge recommendations.
- [DC Wire Gauge Sizing Guide](https://gridwright.com/guides/wire-gauge-sizing-guide) - AWG by amps and distance for 12, 24 and 48 V systems, voltage drop math, common currents from 10 to 100 A, and matching fuses.
- [Series vs Parallel Battery Wiring](https://gridwright.com/blog/series-vs-parallel-battery) - Decision chart and wiring math for connecting batteries in series (higher voltage) or in parallel (more capacity), with common mistakes.
- [Blue Sea Systems Circuit Wizard](https://circuitwizard.bluesea.com/) - Wire size and circuit protection for DC circuits from a marine electrical maker, based in part on marine standards. Its disclaimer asks that a qualified person review the result.
- [Blue Sea Systems Wire Sizing Chart](https://www.bluesea.com/support/reference/535/Voltage_Drop_in_Conductor_-_Wire_Sizing_Chart) - Wire size from current and circuit length at 3% or 10% voltage drop, for 12 and 24 V systems, with worked examples.
- [Southwire Voltage Drop Calculator](https://www.southwire.com/calculator-vdrop) - A wire maker's calculator that finds the wire size for a voltage drop limit, or the voltage drop for a given conductor run, checked against NEC ampacity.
- [NFPA 70 (NEC) Free Access](https://www.nfpa.org/for-professionals/codes-and-standards/list-of-codes-and-standards/free-access) - Read the US National Electrical Code online for free after signing in to an NFPA account. The code includes the US rules for solar PV and energy storage installations.

## Inverters, Generators and Fuel

Inverter size, generator size and fuel use for backup and off-grid systems.

- [Inverter Size Calculator](https://gridwright.com/calculators/power/inverter-size) - Inverter size for your loads, with a surge factor, pure sine wave advice and fuse requirements, for RVs, vans and off-grid systems.
- [Generator Size Calculator](https://gridwright.com/calculators/power/generator-size) - Tick the appliances you want to run to get the running and starting watts a generator needs, from a wattage chart of 62 home, job site and RV appliances.
- [Generator Fuel Consumption Calculator](https://gridwright.com/calculators/power/generator-fuel) - Fuel use, daily cost and runtime per tank for gasoline, diesel, propane and natural gas generators, with altitude and temperature derating.
- [Propane Usage Calculator](https://gridwright.com/calculators/power/propane-usage) - How long a propane tank lasts for heating, cooking and generators, with appliance BTU ratings and tank sizes.
- [CPSC Carbon Monoxide Information Center](https://www.cpsc.gov/Safety-Education/Safety-Education-Centers/Carbon-Monoxide-Information-Center) - US Consumer Product Safety Commission guidance on generator carbon monoxide: run portable generators outside only, at least 20 feet from the home, with the exhaust pointed away.

## Batteries

How batteries charge, age and report their state of charge.

- [LiFePO4 State of Charge Calculator](https://gridwright.com/calculators/solar/lifepo4-voltage-chart) - Enter the resting voltage of a 12 V LiFePO4 battery to get an estimated state of charge.
- [LiFePO4 Voltage Chart](https://gridwright.com/blog/lifepo4-voltage-chart) - State of charge by voltage for single-cell, 12, 24 and 48 V LiFePO4 batteries, with cycle life against depth of discharge and the CC/CV charging stages.
- [Charging LiFePO4 in Freezing Temperatures](https://gridwright.com/blog/lifepo4-cold-charging) - Why LiFePO4 batteries should not be charged below 32°F (0°C), with a temperature chart, three cold-weather solutions and the cost of self-heating batteries.
- [Battery University](https://batteryuniversity.com/) - Free educational site with practical information on battery chemistries, charging, discharging and aging.
- [EU Battery Passport Annex XIII Validator](https://github.com/torkild-alstad/eu-battery-passport-annex-xiii-validator) - Validates EU Battery Regulation (EU) 2023/1542 Annex XIII JSON passports for >2 kWh industrial/ESS and 0 kWh LMT packs and builds GS1 Digital Link QR URIs with Mod-10 checks. Python and Node.js (MIT, zero dependencies).

## Monitoring Platforms

Open-source software that collects readings from batteries, inverters and chargers and shows them in one place.

- [Home Assistant](https://www.home-assistant.io/) - Open-source home automation platform that runs on your own hardware. Its [Energy dashboard](https://www.home-assistant.io/docs/energy/) shows solar production, battery storage and consumption. Python.
- [ESPHome](https://esphome.io/) - Builds firmware for ESP32, ESP8266 and RP2040 boards from YAML files, so a low-cost board can read a BMS, shunt or inverter and report to Home Assistant. C++.
- [ESPHome Bluetooth Proxy](https://esphome.io/components/bluetooth_proxy/) - Turns an ESP32 into a Bluetooth relay, so Home Assistant can reach Bluetooth batteries and power stations that are out of range of its host.
- [HACS](https://hacs.xyz/) - Home Assistant Community Store: install, track and update the custom integrations in the next section from the Home Assistant interface.

## Home Assistant Integrations

Integrations that bring power stations, batteries and chargers into Home Assistant.

- [EcoFlow Cloud](https://github.com/tolwi/hassio-ecoflow-cloud) - Reads and controls EcoFlow power stations and other EcoFlow devices through EcoFlow's cloud MQTT service. Python.
- [EcoFlow BLE](https://github.com/rabits/ha-ef-ble) - Monitors and controls EcoFlow power stations locally over Bluetooth, with no internet connection needed. Python.
- [Anker Solix](https://github.com/thomluther/ha-anker-solix) - Anker SOLIX devices through the Anker cloud and, optionally, Anker's MQTT server. Built first for Anker Solarbank systems; its README explains which portable power stations send data. Python.
- [Bluetti BT](https://github.com/Patrick762/hassio-bluetti-bt) - BLUETTI power stations over Bluetooth, with supported models and controls listed in its library. Python.
- [Jackery](https://github.com/theak/jackery-homeassistant) - Battery level, temperature, input and output power and remaining time for Jackery portable power stations, through your Jackery account. Python.
- [Victron BLE](https://www.home-assistant.io/integrations/victron_ble/) - Built-in integration that reads Victron devices over Bluetooth, including SmartSolar and BlueSolar MPPT chargers, SmartShunt and BMV battery monitors, Orion DC-DC converters and MultiPlus inverter/chargers.
- [Victron MQTT](https://github.com/tomer-w/ha-victron-mqtt) - Connects to a Victron GX device over MQTT, finds devices automatically, and allows control such as inverter mode. Python.
- [Victron GX Modbus TCP](https://github.com/sfstar/hass-victron) - Creates an entity for every register a Victron GX device exposes over Modbus TCP. Python.
- [Renogy BLE](https://github.com/IAmTheMitchell/renogy-ha) - Renogy charge controllers and DC-DC chargers (through BT-1 or BT-2 modules), batteries, inverters and the Smart Shunt 300 over Bluetooth. Python.
- [BLE Battery Management Systems](https://github.com/patman15/BMS_BLE-HA) - Native integration that detects Bluetooth BMS in many lithium batteries without configuration and reads individual cell voltages. Works with ESPHome Bluetooth proxies. Python.
- [BatMON](https://github.com/fl4p/batmon-ha) - Add-on that reads JK, JBD, Daly, ANT, SOK, Supervolt and other BMS over Bluetooth and sends the data to Home Assistant over MQTT. Can also run on its own and write to InfluxDB. Python.
- [Forecast.Solar](https://www.home-assistant.io/integrations/forecast_solar/) - Built-in integration for solar production forecasts for your panels from the Forecast.Solar service.
- [Solcast PV Forecast](https://github.com/BJReplay/ha-solcast-solar) - Solar production forecasts from Solcast, with dampening for local shading. Needs a free Solcast hobbyist account. Python.

## ESPHome Components

Firmware components that let an ESP32 read a BMS, charger or inverter directly over its serial or Bluetooth port.

- [esphome-jk-bms](https://github.com/syssi/esphome-jk-bms) - Monitor and control a JK BMS over UART-TTL or Bluetooth. C++.
- [esphome-jbd-bms](https://github.com/syssi/esphome-jbd-bms) - Monitor and control a JBD (Xiaoxiang) BMS over UART-TTL or Bluetooth. C++.
- [esphome-daly-bms](https://github.com/syssi/esphome-daly-bms) - Monitor a Daly BMS over Bluetooth. C++.
- [esphome-seplos-bms](https://github.com/syssi/esphome-seplos-bms) - Monitor a Seplos BMS over UART, RS485 or Bluetooth. C++.
- [esphome-ant-bms](https://github.com/syssi/esphome-ant-bms) - Monitor and control an ANT BMS over UART. C++.
- [YamBMS](https://github.com/Sleeper85/esphome-yambms) - Merges the data from several BMS on parallel-connected batteries into one battery, with packages for BMS, shunts and balancers. ESPHome YAML.
- [VictronMPPT-ESPHOME](https://github.com/KinDR007/VictronMPPT-ESPHOME) - Reads Victron MPPT chargers, SmartShunt and BMV battery monitors and Phoenix inverters through their VE.Direct port. C++.
- [esphome-pipsolar](https://github.com/syssi/esphome-pipsolar) - Monitor and control PIP-type inverters (MPP Solar, Voltronic and similar) over RS232. C++.

## Victron Venus OS and VRM

Victron's open-source GX software and the tools built around it.

- [Venus OS](https://github.com/victronenergy/venus) - Source and build system for the Linux distribution that runs on Victron GX devices such as the Cerbo GX. Python.
- [Venus OS on Raspberry Pi](https://github.com/victronenergy/venus/wiki/raspberrypi-install-venus-image) - Install guide and supported boards for running Venus OS on a Raspberry Pi.
- [VRM Portal](https://vrm.victronenergy.com/) - Victron's remote monitoring portal for systems with a GX device: energy data, tanks and temperatures, alerts and remote settings.
- [dbus-serialbattery](https://github.com/mr-manuel/venus-os_dbus-serialbattery) - Venus OS driver that lets a GX device, or a Raspberry Pi running Venus OS, communicate with many third-party BMS over RS232, RS485, TTL UART or Bluetooth. Python.
- [node-red-contrib-victron](https://github.com/victronenergy/node-red-contrib-victron) - Node-RED nodes to read from and control Victron Energy products. JavaScript.
- [Venus HTML5 App](https://github.com/victronenergy/venus-html5-app) - Web app and JavaScript library that shows a Venus OS system through MQTT over websockets. TypeScript.

## Inverter and Charge Controller Monitoring

Open-source tools that read off-grid and hybrid inverters and charge controllers directly, instead of a vendor cloud or a paid monitoring box such as SolarAssistant.

- [mpp-solar](https://github.com/jblance/mpp-solar) - Python package with a command library for MPP Solar, Voltronic Axpert and similar inverters and other power devices. Python.
- [docker-voltronic-homeassistant](https://github.com/ned-kelly/docker-voltronic-homeassistant) - Reads Voltronic, Axpert, MPP Solar PIP and similar inverters over RS232 or USB and sends the data to Home Assistant over MQTT, and accepts commands back. C++.
- [sunsynk](https://github.com/kellerza/sunsynk) - Python library and Home Assistant add-on for Deye and Sunsynk hybrid inverters over RS485 Modbus. Python.
- [ha-solarman](https://github.com/davidrapan/ha-solarman) - Reads inverters fitted with Solarman stick loggers on the local network. Python.
- [ha-dessmonitor](https://github.com/andreas-glaser/ha-dessmonitor) - Inverters on Eybond collectors (the SmartESS and WatchPower apps and their rebrands), read locally, through the DessMonitor cloud, or both. Python.
- [renogy-bt](https://github.com/cyrils/renogy-bt) - Python library that reads Renogy charge controllers and batteries through BT-1 or BT-2 Bluetooth modules. Python.
- [OpenDTU](https://github.com/tbnobody/OpenDTU) - ESP32 firmware that talks to Hoymiles, TSUN and Solenso microinverters in place of the maker's cloud gateway, with MQTT and Home Assistant discovery. [Docs](https://www.opendtu.solar/). C++.
- [OpenDTU-OnBattery](https://github.com/hoylabs/OpenDTU-OnBattery) - Fork of OpenDTU that adds battery chargers, BMS, Victron VE.Direct devices and power meters on one ESP32, with a dynamic power limiter. C++.

## Energy Monitoring and Management

Log, graph and control energy across a whole site.

- [OpenEMS](https://github.com/OpenEMS/openems) - Modular open-source energy management system for monitoring and controlling storage, PV and loads. [Website](https://openems.io/). Java.
- [OpenEnergyMonitor](https://openenergymonitor.org/) - Open-source energy monitoring hardware and the [emoncms](https://github.com/emoncms/emoncms) web app (PHP) for logging and graphing energy data, run locally or hosted.
- [IoTaWatt](https://github.com/boblemaire/IoTaWatt) - Open-source, open-hardware WiFi electricity monitor that works with common current transformers. C++.

## Open-Source BMS and Battery Firmware

Battery management systems and battery firmware you can build or modify.

- [diyBMS v4](https://github.com/stuartpittaway/diyBMSv4ESP32) - Do-it-yourself battery management system for lithium-ion packs, with an ESP32 controller. C++.
- [Libre Solar BMS Firmware](https://github.com/LibreSolar/bms-firmware) - Zephyr RTOS firmware for Libre Solar BMS boards based on the bq769x0, bq769x2 or ISL94202 chips. C.
- [foxBMS 2](https://github.com/foxBMS/foxbms-2) - Modular open-source development platform for battery management systems, hardware and software. C.
- [Battery-Emulator](https://github.com/dalathegreat/Battery-Emulator) - Lets an EV battery pack work as home storage by translating between the pack and a supported home inverter. Covers high-voltage packs; read its safety warning first. C++.

## Outage Safety and Preparedness

Planning for a power cut at home.

- [Emergency Water Storage Guide](https://gridwright.com/guides/emergency-water-storage-guide) - Storing and treating water for emergencies, such as when a well pump loses power: FEMA guidelines, containers, purification methods and rainwater collection.
- [Ready.gov Power Outages](https://www.ready.gov/power-outages) - US government advice for before, during and after a power outage, including generator safety and plans for power-dependent medical devices.
- [CDC Carbon Monoxide Poisoning Basics](https://www.cdc.gov/carbon-monoxide/about/index.html) - Symptoms, risk factors and prevention of carbon monoxide poisoning, including from portable generators.

## Books

- [Energy Unlimited](https://www.victronenergy.com/upload/documents/Book-Energy-Unlimited-EN.pdf) - Free book by Reinout Vader of Victron on electricity on boats and other off-grid systems: battery aging, battery monitors, charging, generators and worked examples of daily energy budgets. The current revision dates from 2011.
- [Wiring Unlimited](https://www.victronenergy.com/upload/documents/Wiring-Unlimited-EN.pdf) - Free book from Victron on wiring systems with batteries, inverters and chargers: voltage drop, battery bank wiring, DC cable and fuse selection, communication wiring, AC wiring and grounding.
- [Power from the Sun, 2nd Edition](https://newsociety.com/book/power-from-the-sun-2nd-edition/) - Dan Chiras's guide to generating solar electricity for homes and small businesses. New Society Publishers.

## Videos

- [Off-Grid Garage](https://www.youtube.com/@OffGridGarageAustralia) - A DIYer's videos on taking a house, shed or garage off the grid, built and tested on camera.
- [DIY Solar Power with Will Prowse](https://www.youtube.com/@WillProwse) - Videos on how to build an off-grid solar power system, made for people with no electrical experience.

## Communities

- [DIY Solar Power Forum](https://diysolarforum.com/) - Forum for DIY solar, battery and off-grid builds.
- [Victron Community](https://community.victronenergy.com/) - Victron's own question and answer forum for its products, Venus OS and VRM.
- [Home Assistant Community: Energy](https://community.home-assistant.io/c/energy/) - Forum category on tracking and saving energy with Home Assistant.
- [Second Life Storage & Solar](https://secondlifestorage.com/) - Forum on DIY battery storage for solar.
- [r/SolarDIY](https://www.reddit.com/r/SolarDIY/) - Reddit community for do-it-yourself solar.
- [r/OffGrid](https://www.reddit.com/r/OffGrid/) - Reddit community for living off the grid.
- [r/vandwellers](https://www.reddit.com/r/vandwellers/) - Reddit community for living in vans and other vehicles.
- [r/homeassistant](https://www.reddit.com/r/homeassistant/) - Reddit community for Home Assistant.

## Contributing

Suggestions are welcome, including your own tool or project. Read the [contribution guidelines](contributing.md) first.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors have waived all copyright and related rights to this work.
