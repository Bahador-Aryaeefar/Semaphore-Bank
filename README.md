# Semaphore Bank Simulation

An operating systems exercise that simulates customers moving through a bank, using semaphores to control access to shared resources.

Customers queue for a limited number of turnstiles, cashiers and rooms, each guarded by a counting semaphore with `wait()` and `signal()`. The page animates the simulation so you can watch resources being acquired and released.

**Live demo:** [bank.bahadoor.dev](https://bank.bahadoor.dev)

Built with plain HTML, CSS and JavaScript in a single `index.html`.
