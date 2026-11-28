name: Build OTX 860

on:
  workflow_dispatch:
    inputs:
      branch:
        description: "otxserv2 (OTX 2.16, 8.60) or otxserv3 (OTX 3.8)"
        default: "otxserv2"
      sdk_url:
        description: "SDK zip URL (only for otxserv3, leave empty for otxserv2)"
        required: false
        default: ""

jobs:
  windows:
    runs-on: windows-2022
    steps:
      - name: Clone OTX
        shell: pwsh
        run: |
          git clone --depth 1 --branch "${{ inputs.branch }}" https://github.com/mattyx14/otxserver.git otx
          if ($LASTEXITCODE -ne 0) { exit 1 }

      - name: Patch damage bonus (items damagepercent + reset storage 14335)
        shell: pwsh
        run: |
          $f = Get-ChildItem otx -Recurse -Filter game.cpp | Where-Object { $_.FullName -match '[\\/]src[\\/]' } | Select-Object -First 1
          if (-not $f) { $f = Get-ChildItem otx -Recurse -Filter game.cpp | Select-Object -First 1 }
          if (-not $f) { Write-Host "game.cpp not found"; exit 1 }
          Write-Host "File: $($f.FullName)"

          $latin1 = [Text.Encoding]::GetEncoding(28591)
          $t = [IO.File]::ReadAllText($f.FullName, $latin1)
          if ($t.Contains('OTX_DMG_BONUS')) { Write-Host "already patched"; exit 0 }

          # Prefer the overload that does the real work (CombatParams), fall back to the CombatType_t one
          $sigB = 'bool\s+Game::combatChangeHealth\s*\(\s*const\s+CombatParams\s*&\s*\w+\s*,\s*Creature\s*\*\s*(?<att>\w+)\s*,\s*Creature\s*\*\s*(?<tgt>\w+)\s*,\s*int32_t\s+(?<hc>\w+)[^{]*\{'
          $sigA = 'bool\s+Game::combatChangeHealth\s*\(\s*CombatType_t\s+\w+\s*,\s*Creature\s*\*\s*(?<att>\w+)\s*,\s*Creature\s*\*\s*(?<tgt>\w+)\s*,\s*int32_t\s+(?<hc>\w+)[^{]*\{'
          $m = [regex]::Match($t, $sigB)
          if (-not $m.Success) { $m = [regex]::Match($t, $sigA) }

          if (-not $m.Success) {
            Write-Host "combatChangeHealth signature not found. Overloads in file:"
            $sigs = Select-String -Path $f.FullName -Pattern 'Game::combatChangeHealth' | ForEach-Object { "$($_.LineNumber): $($_.Line.Trim())" }
            $sigs
            ("=== combatChangeHealth lines in " + $f.FullName) | Out-File $env:GITHUB_STEP_SUMMARY -Encoding utf8
            $sigs | Out-File $env:GITHUB_STEP_SUMMARY -Encoding utf8 -Append
            exit 1
          }
          Write-Host "Matched: $($m.Value)"

          $att = $m.Groups['att'].Value
          $tgt = $m.Groups['tgt'].Value
          $hc  = $m.Groups['hc'].Value

          # Save original function head for debugging (uploaded in otx-log artifact)
          $snip = $t.Substring($m.Index, [Math]::Min(4000, $t.Length - $m.Index))
          Set-Content -Path debug_combatChangeHealth.txt -Value $snip -Encoding utf8

          $helperLines = @(
            '/*OTX_DMG_BONUS*/',
            'static double otxAnyToDouble(const boost::any& v)',
            '{',
            '	if(v.empty())',
            '		return 0.0;',
            '	if(v.type() == typeid(int32_t))',
            '		return (double)boost::any_cast<int32_t>(v);',
            '	if(v.type() == typeid(uint32_t))',
            '		return (double)boost::any_cast<uint32_t>(v);',
            '	if(v.type() == typeid(int64_t))',
            '		return (double)boost::any_cast<int64_t>(v);',
            '	if(v.type() == typeid(uint64_t))',
            '		return (double)boost::any_cast<uint64_t>(v);',
            '	if(v.type() == typeid(float))',
            '		return (double)boost::any_cast<float>(v);',
            '	if(v.type() == typeid(double))',
            '		return boost::any_cast<double>(v);',
            '	if(v.type() == typeid(std::string))',
            '		return atof(boost::any_cast<std::string>(v).c_str());',
            '	return 0.0;',
            '}',
            'static double otxAnyToDouble(const boost::any* v)',
            '{',
            '	return v ? otxAnyToDouble(*v) : 0.0;',
            '}',
            'static double otxGetDamageBonusPercent(Player* player)',
            '{',
            '	if(!player)',
            '		return 0.0;',
            '	double items = 0.0;',
            '	for(int32_t s = SLOT_HEAD; s <= SLOT_AMMO; ++s)',
            '	{',
            '		Item* item = player->getInventoryItem((slots_t)s);',
            '		if(!item)',
            '			continue;',
            '		items += otxAnyToDouble(item->getAttribute(std::string("damagepercent")));',
            '	}',
            '	if(items > 20.0)',
            '		items = 20.0;',
            '	double reset = 0.0;',
            '	std::string rs;',
            '	if(player->getStorage(14335, rs))',
            '	{',
            '		int32_t r = atoi(rs.c_str());',
            '		if(r > 200)',
            '			r = 200;',
            '		if(r > 0)',
            '			reset = r * 2.5;',
            '	}',
            '	return items + reset;',
            '}'
          )
          $helper = ($helperLines -join "`n") + "`n`n"

          $callLines = @(
            '	if(@HC@ < 0 && @ATT@ && @ATT@ != @TGT@ && @ATT@->getPlayer())',
            '	{',
            '		double otxBonus = otxGetDamageBonusPercent(@ATT@->getPlayer());',
            '		if(otxBonus > 0.0)',
            '			@HC@ = (int32_t)(@HC@ * (1.0 + otxBonus / 100.0));',
            '	}'
          )
          $call = ($callLines -join "`n").Replace('@HC@', $hc).Replace('@ATT@', $att).Replace('@TGT@', $tgt)

          # Insert the call first (later position), then the helper (earlier position)
          $t = $t.Insert($m.Index + $m.Length, "`n" + $call + "`n")
          $t = $t.Insert($m.Index, $helper)
          [IO.File]::WriteAllText($f.FullName, $t, $latin1)
          Copy-Item $f.FullName patched_game.cpp -Force
          Write-Host "PATCHED damage bonus in $($f.FullName)"

      - name: Cache Boost
        id: boostcache
        uses: actions/cache@v4
        with:
          path: C:\local\boost_1_84_0
          key: boost-1.84-msvc14.3

      - name: Install Boost 1.84
        if: steps.boostcache.outputs.cache-hit != 'true'
        shell: pwsh
        run: |
          curl.exe -L -o boost.exe "https://sourceforge.net/projects/boost/files/boost-binaries/1.84.0/boost_1_84_0-msvc-14.3-64.exe/download"
          if ($LASTEXITCODE -ne 0) { exit 1 }
          Start-Process -FilePath .\boost.exe -ArgumentList '/VERYSILENT','/SUPPRESSMSGBOXES','/NORESTART','/DIR=C:\local\boost_1_84_0' -Wait
          if (-not (Test-Path C:\local\boost_1_84_0\boost)) { Write-Host "Boost install failed"; exit 1 }

      - name: Install SDK (optional)
        if: ${{ inputs.sdk_url != '' }}
        shell: pwsh
        run: |
          curl.exe -L -o sdk.zip "${{ inputs.sdk_url }}"
          if ($LASTEXITCODE -ne 0) { exit 1 }
          Expand-Archive sdk.zip -DestinationPath C:\sdk -Force
          $root = (Get-ChildItem C:\sdk -Recurse -Filter registerenv.bat | Select-Object -First 1).DirectoryName
          if (-not $root) { Write-Host "registerenv.bat not found"; Get-ChildItem C:\sdk | Select-Object Name; exit 1 }
          Add-Content $env:GITHUB_ENV "SDK-NOBOOST=$root"

      - name: Cache vcpkg libs
        id: vcpkgcache
        uses: actions/cache@v4
        with:
          path: C:\vcpkg\installed
          key: vcpkg-otx-luajit-libxml2-mariadb-openssl-zlib-mpir-sqlite3-v1

      - name: Install vcpkg libs
        if: steps.vcpkgcache.outputs.cache-hit != 'true'
        shell: pwsh
        run: |
          $vc = $env:VCPKG_INSTALLATION_ROOT
          & "$vc\vcpkg.exe" install luajit:x64-windows libxml2:x64-windows libmariadb:x64-windows openssl:x64-windows zlib:x64-windows mpir:x64-windows sqlite3:x64-windows --disable-metrics

      - name: List vcpkg libs
        shell: pwsh
        run: |
          $inst = "$env:VCPKG_INSTALLATION_ROOT\installed\x64-windows"
          Write-Host "=== lua headers ==="
          Get-ChildItem "$inst\include" -Recurse -Include luajit.h,lua.h,luaconf.h | Select-Object -ExpandProperty FullName
          Write-Host "=== all libs ==="
          Get-ChildItem "$inst\lib" -Filter *.lib | Select-Object -ExpandProperty Name

      - name: Inspect project dependencies
        shell: pwsh
        run: |
          $proj = Get-ChildItem otx -Recurse -Filter TheOTXServer.vcxproj | Select-Object -First 1
          Write-Host "Project: $($proj.FullName)"
          $t = Get-Content $proj.FullName -Raw
          foreach ($tag in 'AdditionalIncludeDirectories','AdditionalLibraryDirectories','AdditionalDependencies','PreprocessorDefinitions','PlatformToolset') {
            Write-Host "=== $tag ==="
            [regex]::Matches($t, "<$tag>(.*?)</$tag>") | ForEach-Object { $_.Groups[1].Value } | Sort-Object -Unique
          }

      - name: Build with auto-fix
        id: build
        shell: pwsh
        run: |
          $ErrorActionPreference = 'Continue'
          $vc        = $env:VCPKG_INSTALLATION_ROOT
          $inst      = "$vc\installed\x64-windows"
          $boostRoot = 'C:\local\boost_1_84_0'
          $boostLib  = "$boostRoot\lib64-msvc-14.3"
          $shim      = Join-Path $PWD 'libshim'
          New-Item -ItemType Directory -Force $shim | Out-Null
          $env:BOOST_ROOT = $boostRoot
          $latin1 = [Text.Encoding]::GetEncoding(28591)

          $extraInc = New-Object System.Collections.Generic.List[string]
          $extraLib = New-Object System.Collections.Generic.List[string]
          $defines  = New-Object System.Collections.Generic.List[string]
          foreach ($d in '_HAS_AUTO_PTR_ETC=1','_CRT_SECURE_NO_WARNINGS','_WINSOCK_DEPRECATED_NO_WARNINGS','_SILENCE_ALL_CXX17_DEPRECATION_WARNINGS','_SILENCE_CXX17_ITERATOR_BASE_CLASS_DEPRECATION_WARNING','BOOST_BIND_GLOBAL_PLACEHOLDERS','BOOST_ASIO_ENABLE_OLD_SERVICES') { $defines.Add($d) }

          # LuaJIT headers FIRST
          $luajitH = Get-ChildItem "$inst\include" -Recurse -Filter luajit.h -ErrorAction SilentlyContinue | Select-Object -First 1
          if ($luajitH) { $extraInc.Add($luajitH.DirectoryName); Write-Host "LuaJIT include: $($luajitH.DirectoryName)" }
          else { Write-Host "WARNING: luajit.h not found" }
          $extraInc.Add($boostRoot)
          $extraLib.Add($shim); $extraLib.Add("$inst\lib")
          if (Test-Path $boostLib) { $extraLib.Add($boostLib) }

          # Lua lib aliases
          $lj = Get-ChildItem "$inst\lib" -Filter lua51.lib -ErrorAction SilentlyContinue | Select-Object -First 1
          if (-not $lj) { $lj = Get-ChildItem "$inst\lib" -Filter *luajit*.lib -ErrorAction SilentlyContinue | Select-Object -First 1 }
          if ($lj) {
            foreach ($n in 'lua51.lib','lua5.1.lib','lua.lib','luajit.lib','lua5.1-static.lib') { Copy-Item $lj.FullName (Join-Path $shim $n) -Force }
            Write-Host "Lua lib aliases created from $($lj.Name)"
          }

          # OpenSSL 1.0 names -> OpenSSL 3 libs
          $crypto = Join-Path "$inst\lib" 'libcrypto.lib'
          $ssl    = Join-Path "$inst\lib" 'libssl.lib'
          if (Test-Path $crypto) { foreach ($n in 'libeay32.lib','libeay.lib','eay32.lib') { Copy-Item $crypto (Join-Path $shim $n) -Force }; Write-Host "OpenSSL crypto aliases created" }
          if (Test-Path $ssl)    { foreach ($n in 'ssleay32.lib','ssleay.lib','ssl32.lib')  { Copy-Item $ssl    (Join-Path $shim $n) -Force }; Write-Host "OpenSSL ssl aliases created" }

          # Other common aliases
          $map = @{
            'sqlite.lib'      = 'sqlite3.lib'
            'libmysql.lib'    = 'libmariadb.lib'
            'mysqlclient.lib' = 'libmariadb.lib'
            'libxml2_a.lib'   = 'libxml2.lib'
            'libxml.lib'      = 'libxml2.lib'
            'zlib1.lib'       = 'zlib.lib'
            'zdll.lib'        = 'zlib.lib'
            'libgmp.lib'      = 'mpir.lib'
            'gmp.lib'         = 'mpir.lib'
            'libgmpxx.lib'    = 'mpir.lib'
          }
          foreach ($k in $map.Keys) {
            $src = Join-Path "$inst\lib" $map[$k]
            if (Test-Path $src) { Copy-Item $src (Join-Path $shim $k) -Force }
          }

          $tried = @{}

          function Install-Port([string]$port) {
            if ($tried.ContainsKey($port)) { return $false }
            $tried[$port] = $true
            Write-Host ">>> vcpkg install $port"
            & "$vc\vcpkg.exe" install "${port}:x64-windows" --disable-metrics 2>&1 | Tee-Object -FilePath "vcpkg-$port.log" | Select-Object -Last 3
            return ($LASTEXITCODE -eq 0)
          }

          function Ports-ForHeader([string]$h) {
            $h = $h.ToLower()
            switch -regex ($h) {
              '^libxml/'                         { return @('libxml2') }
              '^(lua|lauxlib|lualib|luaconf|luajit)' { return @('luajit') }
              '^(mysql|errmsg|mysqld_error)'     { return @('libmariadb') }
              '^gmp'                             { return @('gmp','mpir') }
              '^openssl/'                        { return @('openssl') }
              '^zlib'                            { return @('zlib') }
              '^sqlite3'                         { return @('sqlite3') }
              '^pugi'                            { return @('pugixml') }
              '^crypto'                          { return @('cryptopp') }
              '^curl/'                           { return @('curl') }
              '^iconv'                           { return @('libiconv') }
              '^boost/'                          { return @() }
              default { return @(([IO.Path]::GetFileNameWithoutExtension($h)) -replace '[^a-z0-9]','') }
            }
          }

          function Ports-ForLib([string]$l) {
            $l = ($l.ToLower() -replace '\.lib$','')
            switch -regex ($l) {
              'xml'               { return @('libxml2') }
              'lua'               { return @('luajit') }
              'mysql|mariadb'     { return @('libmariadb') }
              'gmp|mpir'          { return @('gmp','mpir') }
              'ssl|eay|crypto'    { return @('openssl') }
              'zlib|^z$'          { return @('zlib') }
              'sqlite'            { return @('sqlite3') }
              'iconv'             { return @('libiconv') }
              default             { return @(($l -replace '^lib','')) }
            }
          }

          function Find-IncludeRoot([string]$h) {
            $rel = $h -replace '/','\'
            if (Test-Path (Join-Path $boostRoot $rel)) { return $boostRoot }
            $name = Split-Path $rel -Leaf
            $c = Get-ChildItem "$inst\include" -Recurse -Filter $name -File -ErrorAction SilentlyContinue |
                 Where-Object { $_.FullName.EndsWith($rel, [StringComparison]::OrdinalIgnoreCase) } | Select-Object -First 1
            if ($c) { return $c.FullName.Substring(0, $c.FullName.Length - $rel.Length).TrimEnd('\') }
            return $null
          }

          $alias = @{
            'mysql'=@('mariadb','mysql'); 'gmp'=@('mpir','gmp')
            'eay32'=@('libcrypto','crypto'); 'libeay32'=@('libcrypto','crypto'); 'libeay'=@('libcrypto','crypto')
            'ssleay32'=@('libssl','ssl'); 'ssleay'=@('libssl','ssl')
            'ssl'=@('libssl'); 'crypto'=@('libcrypto')
            'lua'=@('lua51','luajit')
          }
          function Norm([string]$n) { return (($n.ToLower() -replace '\.lib$','' -replace '^lib','') -replace '[^a-z0-9]','') }

          function Find-LibMatch([string]$wanted) {
            $w = Norm $wanted
            $names = @($w); if ($alias.ContainsKey($w)) { $names += $alias[$w] }
            if ($w -match '^lua') { $names += 'lua51' }
            if ($w -match 'eay') { $names += 'libcrypto' }
            if ($w -match 'ssleay|^ssl') { $names += 'libssl' }
            $pool = @()
            $pool += Get-ChildItem "$inst\lib" -Filter *.lib -File -ErrorAction SilentlyContinue
            if (Test-Path $boostLib) { $pool += Get-ChildItem $boostLib -Filter *.lib -File -ErrorAction SilentlyContinue }
            foreach ($n in $names) {
              $nn = Norm $n
              $hit = $pool | Where-Object { (Norm $_.Name) -eq $nn } | Select-Object -First 1
              if ($hit) { return $hit.FullName }
            }
            foreach ($n in $names) {
              $nn = Norm $n
              if ($nn.Length -lt 3) { continue }
              $hit = $pool | Where-Object { $cn = Norm $_.Name; $cn.Length -ge 3 -and ($cn.Contains($nn) -or $nn.Contains($cn)) } | Select-Object -First 1
              if ($hit) { return $hit.FullName }
            }
            return $null
          }

          # MySQL: libmariadb 3.4+ forces TLS; XAMPP MySQL has no SSL -> disable enforcement before every connect
          $helperLines = @(
            '/*OTX_NOSSL*/',
            '#ifndef OTX_NOSSL_HELPER',
            '#define OTX_NOSSL_HELPER',
            'static inline MYSQL* otx_real_connect(MYSQL* m, const char* h, const char* u, const char* p, const char* d, unsigned int port, const char* s, unsigned long f) {',
            '  char o = 0;',
            '  mysql_options(m, MYSQL_OPT_SSL_ENFORCE, &o);',
            '  mysql_options(m, MYSQL_OPT_SSL_VERIFY_SERVER_CERT, &o);',
            '  return (mysql_real_connect)(m, h, u, p, d, port, s, f);',
            '}',
            '#endif'
          )
          $helper = "`n" + ($helperLines -join "`n") + "`n"
          $incPattern = '(?m)^[ \t]*#[ \t]*include[ \t]*[<"][^>"]*mysql\.h[>"][^\r\n]*'

          function Apply-Patches {
            $files = Get-ChildItem otx -Recurse -Include *.cpp,*.h,*.hpp -File -ErrorAction SilentlyContinue
            foreach ($f in $files) {
              $txt = [IO.File]::ReadAllText($f.FullName, $latin1)
              $new = $txt

              # libxml2 >= 2.12
              $new = $new -replace '\bxmlErrorPtr\b', 'const xmlError*'
              $new = $new -replace 'const\s+const\s+xmlError\*', 'const xmlError*'

              # MySQL no-TLS patch
              $new = [regex]::Replace($new, '\bmysql_real_connect\s*\(', 'otx_real_connect(')
              if ($new -notmatch 'OTX_NOSSL') {
                $m = [regex]::Match($new, $incPattern)
                if ($m.Success) { $new = $new.Insert($m.Index + $m.Length, $helper) }
              }

              if ($new -ne $txt) {
                [IO.File]::WriteAllText($f.FullName, $new, $latin1)
                Write-Host "PATCHED: $($f.FullName)"
              }
            }
          }

          function Write-Targets {
            $inc  = ($extraInc -join ';'); $lib = ($extraLib -join ';'); $defs = ($defines -join ';')
            $lines = @(
              '<Project>',
              '  <PropertyGroup>',
              "    <IncludePath>`$(IncludePath);$inc</IncludePath>",
              "    <LibraryPath>`$(LibraryPath);$lib</LibraryPath>",
              '  </PropertyGroup>',
              '  <ItemDefinitionGroup>',
              '    <ClCompile>',
              "      <AdditionalIncludeDirectories>$inc;%(AdditionalIncludeDirectories)</AdditionalIncludeDirectories>",
              "      <PreprocessorDefinitions>$defs;%(PreprocessorDefinitions)</PreprocessorDefinitions>",
              '      <TreatWarningAsError>false</TreatWarningAsError>',
              '      <SDLCheck>false</SDLCheck>',
              '      <AdditionalOptions>/FS /bigobj /permissive /wd4996 /wd4244 /wd4267 /wd4018 /wd4838 %(AdditionalOptions)</AdditionalOptions>',
              '    </ClCompile>',
              '    <Link>',
              "      <AdditionalLibraryDirectories>$lib;%(AdditionalLibraryDirectories)</AdditionalLibraryDirectories>",
              '    </Link>',
              '  </ItemDefinitionGroup>',
              '</Project>'
            )
            Set-Content -Path "$PWD\otx\Directory.Build.targets" -Value $lines -Encoding UTF8
          }

          $sln = (Get-ChildItem otx -Recurse -Filter TheOTXServer.sln | Select-Object -First 1).FullName
          if (-not $sln) { Write-Host "TheOTXServer.sln not found"; exit 1 }
          $msb = & "${env:ProgramFiles(x86)}\Microsoft Visual Studio\Installer\vswhere.exe" -latest -requires Microsoft.Component.MSBuild -find MSBuild\**\Bin\MSBuild.exe | Select-Object -First 1

          $seen = @{}
          $ok = $false
          foreach ($i in 1..20) {
            Apply-Patches
            Write-Targets
            Write-Host "=============== build attempt $i ==============="
            & $msb $sln /m /nologo /p:Configuration=Release /p:Platform=x64 /p:PlatformToolset=v143 /verbosity:minimal 2>&1 | Tee-Object -FilePath build.log
            if ($LASTEXITCODE -eq 0) { $ok = $true; break }

            $log = Get-Content build.log -Raw
            $changed = $false

            foreach ($m in [regex]::Matches($log, "Cannot open include file: '([^']+)'")) {
              $h = $m.Groups[1].Value
              if ($seen["H:$h"]) { continue }; $seen["H:$h"] = $true
              $root = Find-IncludeRoot $h
              if (-not $root) {
                foreach ($p in (Ports-ForHeader $h)) {
                  if (Install-Port $p) { $root = Find-IncludeRoot $h; if ($root) { break } }
                }
              }
              if ($root) {
                if (-not $extraInc.Contains($root)) { $extraInc.Add($root); $changed = $true; Write-Host "FIX include: $h -> $root" }
              } else { Write-Host "UNRESOLVED header: $h" }
            }

            foreach ($m in [regex]::Matches($log, "cannot open (?:input )?file '([^']+)'")) {
              $f = Split-Path $m.Groups[1].Value -Leaf
              if ($seen["L:$f"] -or $f -notmatch '\.lib$') { continue }; $seen["L:$f"] = $true
              if (Test-Path (Join-Path $shim $f)) { $changed = $true; Write-Host "Shim already exists for $f, retrying"; continue }
              $hit = Find-LibMatch $f
              if (-not $hit) {
                foreach ($p in (Ports-ForLib $f)) {
                  if (Install-Port $p) { $hit = Find-LibMatch $f; if ($hit) { break } }
                }
              }
              if ($hit) { Copy-Item $hit (Join-Path $shim $f) -Force; $changed = $true; Write-Host "FIX lib: $f <- $hit" }
              else { Write-Host "UNRESOLVED lib: $f" }
            }

            if (($log -match 'C2589|C2059[^\r\n]*\b(min|max)\b') -and -not $defines.Contains('NOMINMAX')) {
              $defines.Add('NOMINMAX'); $changed = $true; Write-Host "FIX: NOMINMAX"
            }
            if (($log -match 'C2371|C2011|winsock') -and -not $defines.Contains('WIN32_LEAN_AND_MEAN')) {
              $defines.Add('WIN32_LEAN_AND_MEAN'); $changed = $true; Write-Host "FIX: WIN32_LEAN_AND_MEAN"
            }
            if ($log -match 'MSB4126|MSB4057[^\r\n]*x64') { Write-Host "Project has no x64 configuration"; break }
            if (-not $changed) { Write-Host "No known fix matched, stopping."; break }
          }
          if (-not $ok) { exit 1 }

      - name: Show errors
        if: failure()
        shell: pwsh
        run: |
          $s = @()
          if (Test-Path build.log) {
            $s += "=== unique errors (last 80) ==="
            $s += Select-String -Path build.log -Pattern 'error C\d+|error LNK\d+|error MSB\d+|fatal error|warning LNK4272' |
                  ForEach-Object { $_.Line.Trim() } | Select-Object -Unique | Select-Object -Last 80
          } else { $s += "build.log not found" }
          $s
          $s | Out-File $env:GITHUB_STEP_SUMMARY -Encoding utf8

      - name: Collect
        shell: pwsh
        run: |
          New-Item -ItemType Directory -Force out | Out-Null
          Get-ChildItem otx -Recurse -Include *.exe |
            Where-Object { $_.FullName -match 'x64' -and $_.FullName -match 'Release' } |
            Copy-Item -Destination out
          Get-ChildItem otx -Recurse -Include *.dll |
            Where-Object { $_.FullName -match 'x64' -and $_.FullName -match 'Release' } |
            Copy-Item -Destination out -ErrorAction SilentlyContinue
          Get-ChildItem "$env:VCPKG_INSTALLATION_ROOT\installed\x64-windows\bin" -Filter *.dll -ErrorAction SilentlyContinue |
            Copy-Item -Destination out -ErrorAction SilentlyContinue
          Get-ChildItem 'C:\local\boost_1_84_0\lib64-msvc-14.3' -Filter *.dll -ErrorAction SilentlyContinue |
            Copy-Item -Destination out -ErrorAction SilentlyContinue
          foreach ($d in 'data','config.lua','config.lua.dist','schema.sql','schemas') {
            $p = Join-Path otx $d
            if (Test-Path $p) { Copy-Item $p out -Recurse }
          }
          Get-ChildItem out

      - uses: actions/upload-artifact@v4
        with:
          name: otx-windows
          path: out

      - uses: actions/upload-artifact@v4
        if: always()
        with:
          name: otx-log
          path: |
            build.log
            vcpkg-*.log
            otx/Directory.Build.targets
            patched_game.cpp
            debug_combatChangeHealth.txt
          if-no-files-found: ignore
