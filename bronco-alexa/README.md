# Start a Ford Bronco with Alexa

"Alexa, turn on Bronco" starts it. "Alexa, turn off Bronco" stops it.

    Echo Dot -> Home Assistant (at home) -> Ford -> Bronco

## Before you start

You need:

- A Bronco that already remote starts from the Ford app
- An always-on device for [Home Assistant](https://www.home-assistant.io/installation/),
  such as a Raspberry Pi, on the same network as the Echo
- A desktop or laptop for the Ford sign-in step (a phone won't work)

Know the risks:

- **Carbon monoxide.** Only use this when the Bronco is parked outside. Never in
  a garage, even with the door open.
- **The Ford connection is unofficial.** Ford could break it or lock the account
  it uses. Use a second Ford account, as described below.

## Setup

1. **Install Home Assistant.** Give the device a fixed IP address in your
   router, or the Echo will lose it when the address changes.

2. **Create a second Ford account** with a different email. In the Ford app,
   invite it under Settings > Vehicle Access, then accept from your phone.
   [Detailed steps](https://github.com/marq24/ha-fordpass#use-of-a-separate-fordpassthe-lincoln-way-account-is-recommended)

3. **Install the Ford integration.** In Home Assistant 2026.11 or
   newer, open Settings > Marketplace, search for `fordpass` and install the one
   from `marq24/ha-fordpass` (there are similar ones). (Older versions use [HACS](https://hacs.xyz) instead.)
   Then follow the [ha-fordpass instructions](https://github.com/marq24/ha-fordpass#installation-instructions-3-steps)
   and sign in with the second account. The sign-in is the fiddly part: you copy
   a web address out of the browser's developer tools
   ([guide with pictures](https://github.com/marq24/ha-fordpass/blob/main/doc/OBTAINING_TOKEN.md)).
   Treat that address like a password.

4. **Add the Bronco file.** Copy `bronco.yaml` next to Home Assistant's
   `configuration.yaml`, then add this to `configuration.yaml`. If it already has
   a `homeassistant:` line, put the `packages:` part under that one.

   ```yaml
   homeassistant:
     packages:
       bronco: !include bronco.yaml
   ```

   Restart Home Assistant.

5. **Test without Alexa.** With the Bronco outside, turn on **Bronco is parked
   outside** in Home Assistant, then turn on **Bronco**. Get this working before
   moving on.

6. **Connect the Echo.** In the Alexa app, add a device and search for
   **Philips Hue Bridge V1 (round)**. No real Hue bridge is needed. Then open the
   Bronco device and **change its type from Light to Switch**, and keep it out of
   any room or group. Otherwise "turn on the lights" could start the Bronco.

For a nicer phrase, make an Alexa routine: when you say "warm up the Bronco",
turn on Bronco.

## The safety lock

Alexa can't start the Bronco while **Bronco is parked outside** is off. It is off
when first installed and then stays however you leave it. Turn it off before
parking in a garage. Nothing detects the garage for you.

Alexa doesn't ask for a PIN. While **Bronco is parked outside** is on, anyone who
can talk to your Echo can start it.

## If it doesn't work

Alexa may say "OK" even when the Bronco didn't start. The reason appears in Home
Assistant's notifications.

| Problem | Try |
|---|---|
| "Bronco not started" | Turn on **Bronco is parked outside**, or check the Ford integration is online |
| "Start not confirmed" | Check the Ford app first. The doors, hood and tailgate must be closed. After repeated remote starts you may need to drive it before it will start again |
| Alexa can't find it | Open `http://<home-assistant-ip>/description.xml`. If nothing loads, another program is using port 80 |
| Used to work, now nothing | Ford may have changed something. Update ha-fordpass and sign in again |
