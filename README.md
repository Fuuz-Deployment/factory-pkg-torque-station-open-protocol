# Factory Sim Torque Station (Open Protocol) Package

**Part 2 of 2: the Fuuz package.** It installs into your Fuuz tenant and connects it to the **Torque controller (Open Protocol)**
simulator (`openprotocol-torque`), which is [Part 1, Factory Sim Torque Station (Open Protocol)](https://marketplace.fuuz.com/apps/factory-sim-torque-station-open-protocol) and runs in Docker on your own computer.

A wheel-hub fastening station: a nutrunner on an Open Protocol torque controller. Bolt-by-bolt torque traceability tied to the VIN.

The package adds 1 device, 1 device subscription, 6 data flows and 1 screen to your tenant, bound to the device gateway the
[Factory Simulation Suite](https://marketplace.fuuz.com/apps/factory-simulation-suite) installs and pairs as `sims-gateway`.

## Install

1. Install the Factory Simulation Suite once ([how](https://github.com/Fuuz-Deployment/factory-simulation-suite#install)): its installer for Windows, macOS or Linux sets up
   Docker, the launch panel and the shared Fuuz device gateway.
2. Install the simulator, [Factory Sim Torque Station (Open Protocol)](https://marketplace.fuuz.com/apps/factory-sim-torque-station-open-protocol): in the launch panel at http://localhost:7990 click
   **Install** on it, or pick it in the installer's list.
3. Pair the gateway once: open http://localhost:5990, sign in with your Fuuz email, password and domain, pick your
   tenant, keep the suggested gateway user email and click **Create/Log in user**. It pairs as `sims-gateway`.
4. Install this package into the same tenant from the Fuuz Marketplace, or import
   [Plant Sim Torque Station (Open Protocol)@1.0.0.fuuz](Plant%20Sim%20Torque%20Station%20(Open%20Protocol)@1.0.0.fuuz) from this repo.
5. Give yourself the **Plant Simulators** role, then open **Torque Station Dashboard**. The simulator's own page (from the launch panel) walks
   through the same steps under **Connect to Fuuz**.

## What's inside

- Devices: simsTorqueSt10
- Screens: Plant Sim Torque Station Dashboard
- Routes: Torque Station Dashboard
- Data flows: simsDeviceDashboard, simsNativeSeed, simsTorqueSt10Live, simsTorqueOpenProtocol, simsTorqueKeepAlive, simsTorqueCommand
- Roles: Plant Simulators
- Device subscriptions: 1

Version 1.0.0. Built in [fuuz-plant-sim](https://github.com/Fuuz-Deployment/fuuz-plant-sim). For development, demos
and training, not for production use.
