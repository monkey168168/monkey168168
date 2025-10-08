演示过程中，可能的的一些debug

1. 打开PowerShell（管理员权限）
2. 执行以下命令：
powershell
下载Foundry预编译版本
$foundryUrl = "https://github.com/foundry-rs/foundry/releases/latest/download/foundry_nightly_windows_amd64.tar.gz"
$foundryPath = "$env:TEMP\foundry.tar.gz"
$foundryDir = "$env:USERPROFILE\.foundry"

创建目录
New-Item -ItemType Directory -Path "$foundryDir\bin" -Force

下载
Write-Host "下载Foundry..."
Invoke-WebRequest -Uri $foundryUrl -OutFile $foundryPath

解压 (需要tar命令，Windows 10/11自带)
Write-Host "解压Foundry..."
tar -xf $foundryPath -C "$foundryDir\bin"

添加到PATH
$currentPath = [Environment]::GetEnvironmentVariable("PATH", "User")
if ($currentPath -notlike "*$foundryDir\bin*") {
    $newPath = "$currentPath;$foundryDir\bin"
    [Environment]::SetEnvironmentVariable("PATH", $newPath, "User")
    $env:PATH = "$env:PATH;$foundryDir\bin"
}

