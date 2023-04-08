# Release procedure
1. Add features to release log
1. Version csproj
1. Update version and release date in release log
1. Push updated code to master
1. Create GitHub release
    1. Use prev. release as template
    1. Build solution/installer in Release mode
    1. Run CreateSfx.ps1
    1. Add the SFX SprintPlanner installer to the release
    1. Publish release
1. Update AppCast and push to master so that clients see the new version