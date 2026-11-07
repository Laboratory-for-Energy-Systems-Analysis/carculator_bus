Calendar-year lifecycle impacts
===============================

``carculator_bus`` can optionally distribute a completed bus or coach
inventory over calendar years. The normal lifetime LCIA and exports remain
unchanged; temporalization is an additional event-year result.

Quick start
-----------

Complete the family model and inventory first::

   from carculator_bus import (
       BusInputParameters,
       BusModel,
       InventoryBus,
       fill_xarray_from_input_parameters,
   )

   inputs = BusInputParameters()
   inputs.static()
   _, array = fill_xarray_from_input_parameters(
       inputs,
       scope={
           "size": ["13m-city"],
           "powertrain": ["BEV-depot", "ICEV-d"],
           "year": [2025],
       },
   )
   model = BusModel(array)
   model.set_all()
   inventory = InventoryBus(model, scenario="SSP2-NPi")

   schedule = inventory.lifecycle_schedule()
   impacts = inventory.calculate_temporal_impacts()
   audit = inventory.temporal_coverage()

``year`` remains the bus cohort year; ``calendar_year`` identifies the event
year. Results distinguish manufacturing, use, maintenance, replacement and end
of life. ``normalization="functional_unit"`` divides by lifetime
passenger-kilometres; the default reports one vehicle.

Bus and coach maintenance frequency
-----------------------------------

Every modelled bus/coach powertrain uses a one-year maintenance frequency:

.. list-table:: Default bus maintenance timing
   :header-rows: 1
   :widths: 36 18 46

   * - Powertrain
     - Frequency
     - Cell-specific distance threshold
   * - ICEV-d and ICEV-g
     - Every 1 year
     - ``1 * kilometers per year``
   * - HEV-d and PHEV variants
     - Every 1 year
     - ``1 * kilometers per year``
   * - BEV-depot, BEV-opp and other electric variants
     - Every 1 year
     - ``1 * kilometers per year``
   * - FCEV
     - Every 1 year
     - ``1 * kilometers per year``

This is a harmonized model convention, not a universal operator schedule.
Actual intervals depend on city, suburban or coach duty, operating hours and
condition monitoring. Scania's official preventive-maintenance guide, for
example, gives different kilometre limits by bus operation type and requires
engine-oil service at least annually when the kilometre threshold is not met.
See the `Scania preventive-maintenance guide
<https://www.scania.com/content/dam/www/market/au/services/Preventative-Maintenance-Guide_082021.pdf>`_.

The scheduler converts one year into the annual mileage assumed for each bus
cell. A threshold reached at year end belongs to that operating year, so annual
maintenance begins in the cohort year. A final fractional allocation conserves
the aggregate inventory during a partial last year; it is not a claim that a
partial service visit occurs.

Timing by component and exchange type
-------------------------------------

.. list-table:: Bus temporalization contract
   :header-rows: 1
   :widths: 24 19 37 20

   * - Component or burden
     - Lifecycle stage
     - Default timing
     - Recurrence basis
   * - Bus shell, chassis, interior, assembly and lightweighting
     - Manufacturing
     - Cohort year
     - Once per bus
   * - Combustion engine, motor, transmission and power electronics
     - Manufacturing
     - Cohort year
     - Once per bus
   * - Initial traction battery
     - Manufacturing
     - Cohort year
     - Once per bus
   * - Traction-battery replacements
     - Replacement
     - Distance/calendar threshold used by the completed model; throughput is
       used when it is the available lifetime basis
     - Modelled count; deliberately imposed family counts that would otherwise
       fall after service life are spaced within service life
   * - Initial fuel-cell stack and balance of plant
     - Manufacturing
     - Cohort year
     - Once per bus
   * - Fuel-cell replacements
     - Replacement
     - Stack operating-hour lifetime converted with positive-speed cycle average
     - Modelled replacement count
   * - Depot charger and opportunity-charging pantograph
     - Manufacturing
     - Cohort year as the allocated infrastructure exchange
     - No independent charger-replacement event is exposed
   * - Scheduled bus maintenance
     - Maintenance
     - Every operating year
     - Bus-specific annual mileage threshold
   * - Electricity, hydrogen, diesel and methane supply
     - Use
     - Every operating year, including exact distance in the final partial year
     - Per vehicle-kilometre
   * - Exhaust, methane leakage, abrasion, noise and refrigerant emissions
     - Use
     - Every operating year
     - Per vehicle-kilometre
   * - Road construction and road maintenance
     - Use
     - Every operating year
     - Per vehicle-kilometre
   * - Tyres and other wear-part replacements
     - Existing production or maintenance boundary
     - Not separate component events
     - Wear emissions remain annual and distance-proportional
   * - Used replacement battery
     - End of life
     - Each battery-replacement year
     - One disposal share per replacement
   * - Used-bus treatment, final battery and other explicit disposal
     - End of life
     - One year after the final operating year
     - Once at final end of life

Charging-infrastructure lifetime and utilization may affect the amount
allocated to a bus, but no independent replacement ledger is currently exposed.
It is therefore assigned with manufacturing rather than given an invented
replacement date.

Policy overrides
----------------

Use ``TemporalPolicy`` to move manufacturing, change the service interval or
change final end-of-life timing::

   from carculator_utils import TemporalPolicy

   policy = TemporalPolicy(
       manufacturing={
           "vehicle": {-2: 0.2, -1: 0.5, 0: 0.3},
           "battery": {-1: 0.4, 0: 0.6},
       },
       maintenance_interval_years=2,
       end_of_life_offset=1,
   )
   impacts = inventory.calculate_temporal_impacts(policy)

A mapping may target a full ``combined_dim`` label, powertrain, vehicle family
or ``"default"``. A kilometre interval overrides the year frequency::

   distance_based = TemporalPolicy(
       service_intervals={"maintenance": 60_000}
   )

Annual backgrounds, electricity and limitations
------------------------------------------------

Characterization factors and the national electricity mix are interpolated for
each event year. ``background_horizon="hold"`` retains the nearest endpoint;
``"error"`` rejects years outside coverage. Configure the electricity endpoint
with ``background_configuration["temporal electricity horizon"]``.

Only direct foreground exchanges can be dated. Dismantling or disposal embedded
inside background suppliers remains with the supplier event. Fuel-blend shares
remain those of the cohort, while annual electricity used by linked preparation
chains is updated. This is calendar allocation, not discounting or dynamic
atmospheric-fate modelling.

Use ``inventory.lifecycle_events.to_dataset()`` and
``inventory.temporal_coverage(policy)`` to inspect classifications, resolved
maintenance, calendar coverage and horizons. The shared ``carculator_utils``
calendar-year guide is the normative API reference.
