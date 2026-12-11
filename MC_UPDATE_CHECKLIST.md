# Minecraft version update checklist

If there is a new Minecraft version, ensure the steps below are completed. Order matters!  Updating paper is explicity left out, as we follow a version skew policy that keeps the lobby servers on the previous version for a certain amount
of time.

- [ ] Update resource pack
- [ ] Update BetterModel to a version that supports the latest MC release (it generates the pack for the robo model, thats why it's needed)
- [ ] Update Velocity
  - [ ] Check if Java version has been bumped
  - [ ] Lobby proxy
  - [ ] Gateway
- [ ] Update ViaVersion 
  - [ ] Lobby proxy
  - [ ] Gateway
- [ ] Deploy to staging
- [ ] Verify everything works on staging
- [ ] Deploy to prod
