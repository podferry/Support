# What's New

### 2026-12-23
* Improved sync login and added account protection.
* Reliability improvements.

### 2026-11-04
* Enhanced navigation from the Queue tab and player artwork.

### 2026-10-31
* Improved player search results display.

### 2026-10-24
* The player is now a searchable, sortable tile grid with new-episode markers, plus filtering, and density. 

### 2026-08-08
* Beta: Added Kasts support for Hero users; similar to AntennaPod's sync experience on Linux. (No support for gPodder 2.1 POST sync-devices).

### 2026-07-25
* Player handles network failures more gracefully; less likelihood of playback position being reset.

### 2026-07-09
* Database strengthening for improved reliability; major migration.

### 2026-07-01
* Adjusted the maximum player feed size.

### 2026-06-28
* Cloud infrastructure updates; the service might have skipped a beat during maintenance.

Note: If you experience any hiccups, please wait for your local *DNS cache TTL* to expire before troubleshooting.

### 2026-06-17
* _NEW!_ You can now Import and export your podcast subscriptions via OPML (hero).
* Progress bars for previously played episodes are shown in both the Queue and Episodes tabs.
* Fixed: Chapter marker clicks were ignored during playback.

### 2026-06-13
* Improved Homepage, Navigation, and Help tiles.
* Improved Subscriptions and Search tabs experience.
* Enabled navigation from episode view to the full list of podcast episodes.

### 2026-06-12
* Improved player performance and overall experience.

### 2026-06-11
* Password reset support added.
* Backoffice and dashboard experience improvements.

### 2026-06-09
* Revised player state refresh logic
* Updated About page copy to remove references to a "free service"

### 2026-05-31
* Fixed player positioning on chapter selection.

### 2026-05-25
* Optimized CORS handling by caching blocks to minimize failed requests.
* Fixed first-result selection usability in the player Discover tab.

### 2026-05-15
* Fixed players' action updates for selected episode edge cases.

### 2026-05-06
* Fixed players’ orphaned subscriptions with no linked device.

### 2026-05-04
* _NEW!_ You can now manage [devices](https://www.podferry.com/dashboard/devices) directly from your dashboard. Depending on your plan, you can add, edit, or delete devices.

  Note: "Delete" is not a standard protocol command. While deleting a device removes its episode actions and subscription relationships from the server, you may consider to clear local data manually to complete the cleanup.

### 2026-04-14
* Player continuous playback: When an episode ends, the top item in the queue starts automatically.
* Player auto-remove finished episodes from queue.
* Player speed control adjustments.

### 2026-04-09
* Handle BMC past-due grace period.

### 2026-02-14
* Fixed an issue affecting the transition to trial mode.

### 2026-01-26
* Applied minor cosmetic updates to the dashboard settings.

### 2026-01-05
* Transitioning free access to trial accounts to ensure long-term sustainability. All new users and current free users will transition to a 21-day trial. After the trial ends, accounts not on a Supporter or Hero plan will no longer be able to synchronize using PodFerry.

### 2025-11-27
* Enhanced session caching to minimize repeated logins.
* Disregard persistently faulty feeds.

### 2025-11-07
* Player resolved bugs affecting chapter functionality.

### 2025-11-03
* Player now supports auto-chapters from description timestamps.

### 2025-10-31
* Player layout refreshed, including auto-play after seek and other minor tweaks.

### 2025-10-27
* Player updated with mute option and layout improvements.

### 2025-10-22
* PREVIEW! Dark theme is now available — switch theme using the button in the center of the top bar.

### 2025-10-20
* Player playback no longer auto-starts - the first click displays the episode description, and a second click is required to begin playback.

### 2025-08-05
* NEW! Subscriptions can now be exported to OPML format. Available in the Subscriptions tab of the PodFerry web player.
 
### 2025-05-07
* Resolved issue with removing misaligned subscriptions.

### 2025-04-02
* Corrected typo in the Getting Started guide.

### 2025-03-11
* Improved safeguard of unparseable feeds.

### 2025-03-01 
* Improvements to the online player to reflect client updates more quickly; mobile updates remain subject to AntennaPod's periodic sync schedule.
* Improvements to the online player queue, negating the need for manual refreshes.
* Fixed an issue where queued player episodes overrode the timestamp with local time instead of UTC time.
* Implemented subscription quotas for free users to ensure high performance for contributors.
* _FAQ_ and _What's New_ displayed on-site instead of external redirect.
* Support form require registration to reduce spam.

### 2025-02-04
* Confirm subscription cancellation before allowing account deletion.

### 2025-01-07
* Added *reCAPTCHA* to fight the zombies.

### 2024-12-23
* Added *Delete all episodes* button to clear queued episodes. Synchronized devices should be updated accordingly.
* Introduced “What’s New” page.

***

### 2024-01-31
* Service launched
