Alternative Sector Ownership is a powerful and useful tool that has been setup within the UK Sector File to enable observers and mentors to see the same area 'lit up' - or 'owned' - as that of the controller they are observing or teaching. 

As an observer, you need to make a quick change to the .ese file each time you get a new version of the sector file, but otherwise, it couldn't be any more hassle free (or anti-faff)! 

[Please note that, at this time, it is only possible to _observe_ **area** sectors - and not TWR/APP - with full alternative ownership. This does not apply to mentoring.]

**Note:** All of these alternative ownerships only work as long as your primary frequency is 199.998 - i.e. that no primary frequency is selected within the voice setup dialog.

# Set Up

Open up the UK.ese file, and look for the following line, which is clearly labelled near the top:

`EXAMPLE_OBS::199.998:O:O:EXAMPLE:OBS:-:-:`

As an Observer, I use the callsign HS_OBS, so I need to make the following change:

`HS_OBS::199.998:O:O:HS:OBS:-:-:`

Note, that if you use an INS callsign to observe, you would need to change this also:

`HS_INS::199.998:O:O:HS:INS:-:-:`

You will need to **make this change each time you update your sector file**, as it won't be carried over between versions (for obvious reasons).

Done!

# Using Alternative Ownership...

Open up the profile as normal that you would like to observe or mentor using, and connect up to the network.
* **Observing?** You must use the callsign you specified in the .ese file, as above
* **Mentoring TWR/APP?** You need to use a callsign in the format EGXX_M_TWR / EGXX_M_APP
* **Mentoring CTR?** You need to use a callsign in the same format of LON_CM_CTR / LTC_SM_CTR / SCO_M_CTR / STC_M_CTR

Then, go to _OTHER SET_, and open _Sector ownership setup ..._

![](https://i.imgur.com/q0DjoM5.png)

Now click _Select All_

**IMPORTANT!** We have a lot of sectors in the UK and a complicated file, so EuroScope may now look like it's frozen and is going to crash (to desktop). It won't! **Give it a moment**, it will recover, just don't touch anything else!

![](https://i.imgur.com/3Fj2ahB.png)

Now, once EuroScope has had its moment, you should select the drop-down where it will, for now, say _Default_:

Instructions from then on are dependent on what role you would like, so pick the appropriate section below.
* [Observer](https://github.com/VATSIM-UK/UK-Sector-File/wiki/Using-Alternative-Ownership#as-an-observer)
* [TWR/APP Mentor](https://github.com/VATSIM-UK/UK-Sector-File/wiki/Using-Alternative-Ownership#as-a-twrapp-mentor)
* [Area Mentor](https://github.com/VATSIM-UK/UK-Sector-File/wiki/Using-Alternative-Ownership#as-an-area-mentor)

![](https://i.imgur.com/gZ68s3f.png)

## ...as an Observer

Select the '_Observing_ [SECTOR DESCRIPTION]' that corresponds to the sector/controller you would like to observe, then click **OK** to close the window!

Some things to point out:

* This only works for the '_Observing_ [SECTOR DESCRIPTION]' options, and not the '_Mentoring FIN_' or '_Mentoring TWR/APP_'. To observe these positions, we suggest you simply open the _Active airport/runway selector dialog_ and choose the airports for which you want to see the traffic populate lists for.
* All of the options will work as intended, regardless of whether that controller is online or not. Even if LON_C_CTR is not online on the network, selecting '_Observing LON_E_CTR_' will 'own' the area of LON_E_CTR (and LTC_E, LTC_NE). You do not require the position that you select to be online, in order to observe the traffic/airspace it would own.
* The options are dynamic. So if you have selected '_Observing LON_E_CTR_' and LTC_NE_CTR is connected as a real controller, then you will only 'own' the airspace of LON_E_CTR and LTC_E_CTR.

## ...as a TWR/APP Mentor

Select either '_Mentoring FIN_' or '_Mentoring TWR/APP_', then click **OK** to close the window!

![](https://i.imgur.com/b6m5wn0.png)

## ...as an Area Mentor

Select the '_Observing_ [SECTOR DESCRIPTION]' that corresponds to the position you are mentoring, then click **OK** to close the window!

If mentoring SCO_CTR, whilst STC_CTR is also online either as a controller or as another mentoring session, you should select '_Observing Scottish FIR (excl. STC_CTR)_'. [This will be implemented when [this pull request](https://github.com/VATSIM-UK/UK-Sector-File/pull/1666) is merged]