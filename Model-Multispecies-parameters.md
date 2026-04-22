## 1. Transition matrix

* Composed of theta 1 and theta 2 per series (species x stand combination) transition probability parameter
* Gamma is the full transition matrix where we have the probabilities of staying in one state or switching between them
* Partially pooled by species and stand
* The partial pooling has been non-centered due to geometry issues (divergence issues)

_Theta1[f] = grand_logit_theta1 + alpha_theta1_species + alpha_theta1_stand_ : partial pooling 

``//Non-centering of the partial pooling``

  ``vector[S] alpha_theta1_species = sigma_theta1_species * alpha_theta1_species_nc;``
  ``vector[S] alpha_theta2_species = sigma_theta2_species * alpha_theta2_species_nc;``
  
  ``vector[N_stands] alpha_theta1_stand = sigma_theta1_stand * alpha_theta1_stand_nc;``
  ``vector[N_stands] alpha_theta2_stand = sigma_theta2_stand * alpha_theta2_stand_nc;``

## 2. Distribution 

* At the moment I'm working with two NB (negative binomial) that describe the distribution of the seed production for both the low and high state. 
* Due to issues with state switching, we defined a new parameter (log_delta) that allows state 2 to always be higher than state 1.
* the overall seed production is called : _log_omega_
* It is defined as : mean seed production for a state (_log_alpha_low [f]_) + log_area_ratio, exp(log_phi_species[s]) where log_area_ratio is the standardization per trap size and log_phi_species is the overdispersion parameter (coming from the NB) which is specific to each species. 

Naming: 

1. _log_alpha_low [f]_ and log_alpha_high [f] are the overall seed production per state where log_alpha_high is define as the log_sump_exp(log_alpha_low[f], log_delta_high[f] (to ensure state 2 is always higher than state 1)
2. _grand_mean_low_ or _log_delta_high_grand_mean_ = the overall distribution of seed production of the low or the high state ( BEFORE partially pooled by species and stand)
3. _alpha_low_species [s]_, _alpha_low_stands[st]_ = partial pooling on the state 1 by species and stand centered
4. _log__delta_high_species[s]_, _log__delta_high_stand[st]_  --> where the stand partial pooling is non-centered but species centered

## Other parameters

* Rho: is defined per species and is the probability of starting in a state 
* Phi: is the overdispersion parameter and is specific to species and state

