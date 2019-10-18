* Number of participants: 30
* Number of Fitbits: 15 + 2 spare
* Fitbit Model: 14 Versa, 1 Versa-Lite
* Date: October 2019
* Experiment Length: 2 weeks per participant. 2 rounds. 1 month overall


## Setting up fitbits

- 17 organisational fitbit accounts where made which can be found here. You will need to login with your budslab account https://docs.google.com/spreadsheets/d/1W4LGYT9Hwa3uXOt4RPhDFWgwUeWdTCBLWW8ZH98-NmA/edit#gid=1732236810 

- Fitbits where factory reset, update to the latest firmware and then logged in with the above organisational ID

## Recruiting Participants

- Participants where recruited using this google form 
https://docs.google.com/forms/d/1IACLI7MJnE_Rr-m3tlXFH9VhF-vwVuW8wI7lgvXsLow/edit?ts=5da97988

- Participants where then selected, and a confirmation form was sent to confirm their recruitment
https://docs.google.com/forms/u/3/d/1xGPM82kfTTMUdDhS6bBvILKH__-B36yGgHR44sjCA58/edit?usp=drive_web

The following email was drafted 
```
Dear Experiment Participant

Thank you for registering to be part of the human comfort study in the SDE4. We have tentatively registered you for the first batch. 

Please note the change in the experimental dates:
Start Date: Monday 7th October
End Date: Friday 18th October

Please fill out this form by Thursday 26th September to confirm your participation. If you can't participate, then reply to this email as soon as possible.

https://docs.google.com/forms/d/e/1FAIpQLScCccW15_lpybwocEjMZEiWEwVg5nJgqsGV6fmGd0udT3bpSQ/viewform
Onboarding: Onboarding will occur at the budslab office SDE2, level 2 Materials Lab. See attached map below. Please indicate your time in the google form. If you get lost, you can contact us via the following methods
PJ: Whatsapp: +41789444221
PJ: Call: 8104 1242
Yi Ting Whatsapp/Text: 8876 8965
Please carefully read the following documentation, which contains information about the experiment, and what apps to download before the onboarding. 
See the FAQ below, and if you have further questions, feel free to ask them via email.
Kind Regards
PJ and Yi Ting
```

- Particpants often needed to be chased up to sign the second form 

# Day Before Onboarding

- Check that all fitbits and mbients are fully charged


# Onboarding
* Time taken per onboard: 30min to 1 hour

Note: Do not onboard more than 3 participants at a time. The most time efficient strategy is to onboard in groups of 2-3 with 45min in between groups


# Additional Sensor Integration

## Mbient Labs MetaTracker
We integrated an [mbient lab](https://mbientlab.com/) metatracker into the watch strap through a custom 3d printed case. 

### 3d printed case
The 3d printed case can be at this link: [3d Print Case](https://a360.co/2LOojR5)
We recommend using a flexible polymer for the case, and a hard PLA polymer for the lid. 

### Configuring

We recommend configuring the metatracker with the metabase app from mbient. csv files can be automatically processed with the code in the `mbient` directory in this repo

### Pros and Cons
Pros: Reliable when used via the cellphone. The battery lasted about a month when logging just temperature data at 1min intervals

Cons: Very buggy when attempting to automate the data collection and synchronisation. 

## Budslab Strapack

Coming Soon - A custom watch strap for fitbit with integrated environmental sensors

# Additional Localisation Service Integration

Fitbit comes with its own GPS. It is however too weak to work effectively indoors. High-quality indoor localisation was a requirement for us in order to map feedback to specific rooms, on specific floors. Steerpath was the chosen solution.



## Steerpath
 We used [Steerpath](https://steerpath.com/) for indoor positioning. 

Cost: Approximately 6000€ to for a approximately 100 bluetooth beacons which was sufficient to map the SDE4 building (6 stories 8500 sqm floor area). This cost includes the beacons and the Steerpath backend.

We then developed an iPhone and Android application known as Yak, which interfaces with the beacons and submits location data to our cloud database. This location data is then merged with the cozie data via the timestamp, and anonymous user-id







