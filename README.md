Goodix 27c6:5125 Fingerprint Reader on Huawei MateBook 16 (CREM-WXX9) — Debian 13 (Trixie)

Notes and setup steps for getting the Goodix 27c6:5125 fingerprint sensor working with fprintd and a custom/isolated libfprint build on Huawei MateBook 16 (CREM-WXX9) running Debian 13 (Trixie) (including Cutefish OS environments built on Debian 13).

System & Hardware Context

Laptop / Board: Huawei MateBook 16 (CREM-WXX9)

Sensor: Goodix Fingerprint (27c6:5125)

OS: Debian 13 (Trixie)

Stack: libfprint (isolated build), fprintd, PolicyKit, PAM (pam-auth-update)

Setup Steps

1. Isolated Library Placement & fprintd.service Override

Place the custom/isolated libfprint libraries in a dedicated directory so system packages remain untouched, and configure fprintd.service via a systemd drop-in override using LD_LIBRARY_PATH:

sudo systemctl edit fprintd.service


[Service]
Environment="LD_LIBRARY_PATH=/opt/libfprint-goodix5125/lib:/opt/libfprint-goodix5125/lib/x86_64-linux-gnu"


(Adjust the path above to match your actual isolated installation prefix.)

Reload systemd and restart fprintd:

sudo systemctl daemon-reload
sudo systemctl restart fprintd.service


2. Create state-v2 Directory

Create the state-v2 directory with strict root ownership and 0700 permissions:

sudo mkdir -p /var/lib/fprint/goodix-5125-state-v2
sudo chown -R root:root /var/lib/fprint/goodix-5125-state-v2
sudo chmod 0700 /var/lib/fprint/goodix-5125-state-v2


3. PolicyKit Rule for Enrollment

Add a PolicyKit rule so fingerprint enrollment (net.reactivated.fprint.device.enroll) behaves as expected for your session:

sudo tee /etc/polkit-1/rules.d/50-fprintd-enroll.rules <<'EOF'
polkit.addRule(function(action, subject) {
    if (action.id == "net.reactivated.fprint.device.enroll" &&
        subject.isInGroup("sudo")) {
        return polkit.Result.YES;
    }
});
EOF


(Restrict subject or polkit.Result according to your local security preferences.)

Restart Polkit / fprintd if needed:

sudo systemctl restart polkit fprintd.service


4. Enrollment Timing & Touch Cadence (IRQ0080 Note)

During enrollment and scanning, timing and finger contact matter—especially around pre-contact IRQ0080 conditions:

Do not touch the sensor prematurely on the first stage before the prompt/device is ready.

Use a deliberate touch-and-lift rhythm between stages rather than holding or sliding the finger continuously.

Lift cleanly between captures so each sample registers without pre-contact/timing interference.

Enroll and test verification:

fprintd-enroll
fprintd-verify


5. Enable PAM Fingerprint Authentication

Once fprintd-verify succeeds reliably, enable fingerprint authentication in PAM:

sudo pam-auth-update


Select Fingerprint authentication in the dialog, confirm, and test with sudo or your display/lock screen as applicable.

Quick Verification Checklist

[ ] lsusb shows Goodix 27c6:5125

[ ] fprintd.service override sets LD_LIBRARY_PATH and service is active (systemctl status fprintd.service)

[ ] /var/lib/fprint/goodix-5125-state-v2 exists with root:root and mode 0700

[ ] /etc/polkit-1/rules.d/50-fprintd-enroll.rules is in place

[ ] fprintd-enroll and fprintd-verify succeed using clean touch-and-lift timing

[ ] sudo pam-auth-update has Fingerprint authentication enabled
