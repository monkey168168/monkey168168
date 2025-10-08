# Windows环境手动修复指南

## 当前问题诊断
根据您的错误信息，存在以下问题：

### 1. PowerShell执行策略问题 ✅已解决
- 错误：`无法加载文件...因为在此系统上禁止运行脚本`
- 解决方案：已执行 `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser -Force`

### 2. Foundry工具缺失 🔧需要修复
- 错误：`无法将"forge"项识别为 cmdlet、函数、脚本文件或可运行程序的名称`
- 现状：Rust和Cargo已安装，但Foundry安装失败

### 3. Node.js缺失 ❌需要安装
- 错误：`无法将"node"项识别为 cmdlet、函数、脚本文件或可运行程序的名称`
- 现状：Node.js未安装

## 立即解决方案

### 方案A：使用预编译Foundry二进制文件（推荐）

1. 打开PowerShell（管理员权限）
2. 执行以下命令：

```powershell
# 下载Foundry预编译版本
$foundryUrl = "https://github.com/foundry-rs/foundry/releases/latest/download/foundry_nightly_windows_amd64.tar.gz"
$foundryPath = "$env:TEMP\foundry.tar.gz"
$foundryDir = "$env:USERPROFILE\.foundry"

# 创建目录
New-Item -ItemType Directory -Path "$foundryDir\bin" -Force

# 下载
Write-Host "下载Foundry..."
Invoke-WebRequest -Uri $foundryUrl -OutFile $foundryPath

# 解压 (需要tar命令，Windows 10/11自带)
Write-Host "解压Foundry..."
tar -xf $foundryPath -C "$foundryDir\bin"

# 添加到PATH
$currentPath = [Environment]::GetEnvironmentVariable("PATH", "User")
if ($currentPath -notlike "*$foundryDir\bin*") {
    $newPath = "$currentPath;$foundryDir\bin"
    [Environment]::SetEnvironmentVariable("PATH", $newPath, "User")
    $env:PATH = "$env:PATH;$foundryDir\bin"
}

# 清理
Remove-Item $foundryPath -Force

Write-Host "Foundry安装完成！重新启动PowerShell后生效。"
```

### 方案B：Node.js安装

1. 访问 https://nodejs.org/
2. 下载LTS版本（推荐v20.x）
3. 运行安装程序，选择"添加到PATH"选项
4. 或者使用PowerShell：

```powershell
# 使用Chocolatey安装Node.js
Set-ExecutionPolicy Bypass -Scope Process -Force
[System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072
iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))
choco install nodejs -y
```

### 方案C：快速验证脚本

创建并运行此脚本来验证环境：

```powershell
# 保存为 verify_environment.ps1
Write-Host "🔍 环境验证" -ForegroundColor Cyan

$tools = @{
    "rustc" = "Rust编译器"
    "cargo" = "Cargo"
    "forge" = "Foundry Forge"
    "cast" = "Foundry Cast"
    "anvil" = "Foundry Anvil"
    "node" = "Node.js"
    "npm" = "NPM"
}

foreach ($tool in $tools.Keys) {
    try {
        $version = & $tool --version 2>$null
        if ($version) {
            Write-Host "✅ $($tools[$tool]): $($version.Split("`n")[0])" -ForegroundColor Green
        } else {
            Write-Host "❌ $($tools[$tool]): 未安装" -ForegroundColor Red
        }
    } catch {
        Write-Host "❌ $($tools[$tool]): 未安装" -ForegroundColor Red
    }
}

Write-Host "`n当前PATH包含的Foundry路径："
$env:PATH -split ";" | Where-Object { $_ -like "*foundry*" -or $_ -like "*cargo*" }
```

## 立即可用的替代方案

如果上述方案都有问题，可以使用Docker环境：

### Docker方案（最可靠）

1. 安装Docker Desktop for Windows
2. 创建Dockerfile：

```dockerfile
FROM ghcr.io/foundry-rs/foundry:latest

WORKDIR /workspace
COPY . .

# 安装Node.js
RUN apk add --no-cache nodejs npm

CMD ["bash"]
```

3. 运行命令：
```powershell
# 构建Docker镜像
docker build -t foundry-poc .

# 运行POC
docker run -it --rm -v ${PWD}:/workspace foundry-poc
```

## 下一步操作

### 立即执行（按优先级）：

1. **立即安装Node.js**（5分钟）
   - 下载：https://nodejs.org/
   - 安装时选择"Add to PATH"

2. **安装Foundry预编译版本**（2分钟）
   - 执行上面的PowerShell脚本

3. **重启PowerShell**
   - 确保环境变量生效

4. **验证安装**
   ```powershell
   forge --version
   cast --version
   anvil --version
   node --version
   ```

5. **运行POC测试**
   ```powershell
   cd "d:\代码审计\immunefi\Attackathon\attackathon-plume-network-main\smart-wallets"
   forge test --match-test testExploit -vvv
   ```

## 如果仍有问题

请提供以下信息：
1. `$env:PATH` 的完整输出
2. `Get-ExecutionPolicy` 的结果  
3. `rustc --version` 的输出
4. Windows版本：`Get-ComputerInfo | Select WindowsProductName, WindowsVersion`

我将根据具体情况提供针对性解决方案。
