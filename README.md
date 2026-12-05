$u = "lonyoriconsulting-maker"
$gh = "https://" + "github." + "com/" + $u
$pg = "https://" + $u + ".github." + "io"

$p1 = @"
# LERO Systems / Consulting
**Lonyori Ole-Meiludie** • Founder & Principal Digital Twin & Systems Architect  
📍 **Arusha, Tanzania** (`3.39° S, 36.68° E`) • Swahili-First, Offline-First & AI-Enabled Operational Systems
"@
Set-Content -Path "D:\blender-3d\PROFILE_README.md" -Value $p1 -Encoding UTF8
Write-Host "[1/3] Saved header." -ForegroundColor Green
