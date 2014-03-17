Let's take a look at the scenario.json file which was contained in the sample data set.

```json
{
	"database_name" : "chicago",
	"output_dir_name" : "output",
	"output_network_moe_for_simulation_interval" : false,
	"output_link_moe_for_assignment_interval" : false,
	"starting_time_hh_mm" : "00:00",
	"ending_time_hh_mm" : "24:00",
	"rng_type" : "RANDOM",
	"merging_mode" : "PROPORTION_TO_DEMAND",
	"jam_density_constraints_enforced" : false,
	"maximum_flow_rate_constraints_enforced" : true,
	"enroute_switching_enabled" : true,
	"enroute_switching_on_excessive_delay" : true,
	"use_tmc" : true,
	"use_network_events" : true,
	"ramp_metering_flag" : false,
	"information_compliance_rate_mean" : 1.0,
	"information_compliance_rate_standard_deviation" : 0.0
}
```

These are the majority of configuration options for the fixed demand model, here is a quick overview of what each of them mean:

**database_name:** path to the POLARIS database

**output_dir_name:** the output path

**output_network_moe_for_simulation_interval:** whether to output 6-second interval network moe snapshots

**output_link_moe_for_assignment_interval:** whether to output 300-second interval link moe snapshots

**starting_time_hh_mm:** what time to start the simulation

**ending_time_hh_mm:** what time to end the simulation

**rng_type:** RANDOM or DETERMINISTIC - whether non-integral link flows will be computed randomly or deterministically

**merging_mode:** for determining intersection supply allocation from multiple incoming flows
* DRIVING_RULE: determined by the type of movement (protected vs unprotected)
* PROPORTION_TO_DEMAND: determined by the relative demand of the incoming links
* PROPORTION_TO_LINK: determined by the facility type of the incoming links
* PROPORTION_TO_LANE: determined by the relative number of lanes of the incoming links

**jam_density_constraints_enforced:** whether to enforce jam density constraints when computing intersection flow

**maximum_flow_rate_constraints_enforced:** whether to enforce maximum flow rate constraints when computing intersection flow

**enroute_switching_enabled:** whether to enable enroute switching

**enroute_switching_on_excessive_delay:** whether to enable enroute switching for travelers who have been delayed significantly

**use_tmc:** whether to load the traffic management center and other its components

**use_network_events:** whether to load the weather and traffic accident events

**ramp_metering_flag:** whether to enable ramp meters or not

**information_compliance_rate_mean:** what average percentage of travelers respond to the ITS warnings

**information_compliance_rate_standard_deviation:** standard deviation for information_compliance_rate_mean