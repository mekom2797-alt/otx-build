      - name: Find mounts/auras support
        shell: pwsh
        run: |
          $files = Get-ChildItem otx -Recurse -Include *.cpp,*.h,*.xml -File
          $out = foreach ($pat in 'lookMount','mount','lookAura','aura','lookWings','outfits.xml') {
            "######## $pat"
            $files | Select-String -SimpleMatch $pat | Select-Object -First 15 |
              ForEach-Object { "$($_.Path):$($_.LineNumber): $($_.Line.Trim())" }
          }
          $out | Set-Content dump_mounts.txt -Encoding utf8
          $out | Select-Object -First 150 | Out-File $env:GITHUB_STEP_SUMMARY -Encoding utf8 -Append
