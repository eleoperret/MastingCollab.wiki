# # Masting model 

Research Questions and Hypotheses
1) Do species exhibit interspecific synchrony in seed production at Mount Rainier National Park?
Hypothesis: Preliminary results suggest interspecific synchrony among several species.
Approach: For each site, calculating yearly means seed production per species. Quantify synchrony using the variance ratio (Loreau & de Mazancourt) applied to species-level time series. Compare observed synchrony against null expectations?
2) Is seed production synchronized within species (intraspecific synchrony) across sites at Mount Rainier?
Approach: For each species, compare annual seed production across sites. Apply the variance ratio to multisite time series for that single species. Compare synchrony levels between species to see which species show tighter intraspecific coupling.
3) Is total resource availability (g/m²) temporally synchronized from the perspective of seed predators?
Note: Synchrony in total resource availability may drive predator responses and link to the seed predator satiation hypothesis.
Approach: Define a metric for resource availability (e.g., annual total seed fall per m² or a nutritional index if species differ strongly in energetic value). Identify years of low vs. high total availability (resource pulses). Explore how these pulses might relate conceptually to chapters 2 and 3 (predation and predator satiation), without going too far analytically yet.
4) (Potential) How does interspecific synchrony vary along the elevational gradient?
Approach: Estimate interspecific variance ratios separately for each elevation band (site). Examine whether synchrony strengthens or weakens with elevation. 


## ## Model parameters (to modify)
__Model with two distribution : one poisson for the low state and one NB for the high state (masting)__
      
log_omega[1,t] = poisson_log_lpmf(y[t] | log_lambda + log(area[t]/ baseline_area))

log_omega[2,t] = neg_binomial_2_log_lpmf(y[t] | log_alpha[f] + log(area[t]/ baseline_area), phi)

## ## Variables: 
N = Number of observations

F = Number of stands

y = Seed production per year (from seed_data$total_viable_seeds)
start_idxs = Start year for a stand
end_idx = End year for a stand
area = total area of traps for a stand and a specific year

## ## Parameters: 

rho = initial state probabilities

theta1 = State 1

theta2[F] = State 2

log_lambda = mean for low years

log_mu = mean for high years

stand_effect_raw = stand deviations

sigma = stand SD

phi = overdispersion parameter for my Negative binomial (for the high state)

### ### Transformed parameters 
* * baseline_area = min(area) #Used for standardizing by trap see model below

* * log_alpha[f] = log_mu + stand_effect_raw[f] * sigma # Used to partial pool my high seed production by stand --> This is the mean seed production for the high state (masting) partially pooled

* * Gamma[F] = stand-specific transition matrices composed of theta 1 and theta 2

    Gamma[f][1,1] = theta1[f];

    Gamma[f][1,2] = 1 - theta1[f];

    Gamma[f][2,1] = 1 - theta2[f];

    Gamma[f][2,2] = theta2[f];

* * log_omega = log-likelihood per year × state
    








