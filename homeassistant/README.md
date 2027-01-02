## Home Assistant Setup

### 1. Enable Packages & Add MQTT Entities
1. Make sure packages are enabled in your Home Assistant `/config/configuration.yaml`:
   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```
   *(If you just added this line, create the `/config/packages` folder and restart Home Assistant once).*
2. Copy [`homeassistant/packages/daikin_ekhbrd.yaml`](homeassistant/packages/daikin_ekhbrd.yaml) into `/config/packages/daikin_ekhbrd.yaml`.
   *(Note: If your P1P2MQTT bridge uses a custom prefix or device name other than `P1P2` and `bridge0`, update the MQTT topics accordingly).*
3. Go to **Developer Tools → YAML** and click **Manually configured MQTT entities** to reload the new sliders and switches.

### 2. Import the Dashboard View
1. In Home Assistant, open your Dashboard (or create a new empty dashboard under **Settings → Dashboards**).
2. Click the **Edit (pencil) icon** in the top-right corner → click the **three dots menu (⋮)** → select **Raw configuration editor**.
3. Paste the contents of [`homeassistant/dashboard_daikin_ekhbrd.yaml`](homeassistant/dashboard_daikin_ekhbrd.yaml) (or append the `views:` section to an existing dashboard) and click **Save**.
<img width="758" height="723" alt="769507016-12801709-46b5-44d5-83a2-7547ccea9a31" src="https://github.com/user-attachments/assets/5d406820-df40-4bae-aedc-82c01ca293a7" />

<img width="756" height="900" alt="obraz" src="https://github.com/user-attachments/assets/7d568227-79f7-4bad-befd-dc76c255145b" />
