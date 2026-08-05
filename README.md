# AZ-104 Ultimate Pattern — Cover 606 Questions (100% Coverage)

> **Triết lý:** Không học vẹt đáp án. Học **Keyword → Pattern → Decision**.
> **Phạm vi:** 606 câu từ output.md (Topic 1-16).
> **Mục tiêu:** Đọc xong file này = trả lời đúng mọi câu hỏi trong dump.

---

## PHẦN 1: KEYWORD MAPPING (Đọc đầu tiên)

### 1.1 Identity & Governance (40 câu - Topic 1)

| Keyword | Pattern | Đáp án |
|---------|---------|--------|
| `associate VM with department` / `cost allocation` | Tags | **C. Assign tags** |
| `conditional access` + `MFA` + `untrusted location` | Grant control | **B. Grant control** (KHÔNG phải session) |
| `Per-Auth` → `Per-Enabled` (MFA usage model) | KHÔNG đổi được | **B. No** (portal/CLI/provider đều No) |
| `DirSync` + `replicate immediately` | Delta sync | `Start-ADSyncSyncCycle -PolicyType Delta` (Initial = No) |
| `bulk invite guest` + `CSV` | `New-AzureADMSInvitation` | **A. Yes** (New-AzureADUser = No) |
| `ARM template` + `password plain text` | Key Vault reference | Drag: Key Vault + Access Policy |
| `review ARM template deployed` | Resource Group → Deployments | **A. Yes** (VM blade/Container blade = No) |
| `co-administrator` | Subscription level | Chỉ ở subscription |

### 1.2 Storage (114 câu - Topic 2)

| Keyword | Pattern | Đáp án |
|---------|---------|--------|
| `read from secondary` | RA-GRS | **B. Read-access geo-redundant** |
| `zone redundancy` | ZRS | Zone-redundant storage |
| `hot/cool/archive` | Access tier | Hot (frequent), Cool (infrequent), Archive (offline) |
| `soft delete` + `recover deleted blob` | Enable soft delete | Recovery window 7-90 days |
| `immutable` + `legal hold` | WORM compliance | Time-based retention / Legal hold |
| `lifecycle management` | Auto move/delete | Set tier transition rules |
| `SAS` + `expiry warning` | Recommended limit | Configure upper limit |
| `customer-managed key` + `storage` | RSA 2048/3072/4096 | Key Vault + Disk Encryption Set |
| `Azure Files` + `SMB` + `identity` | AD DS authentication | Enable identity-based access trước |
| `AzCopy` + `recursive` | `--recursive` flag | `azcopy copy --recursive` |
| `Import/Export` | CSV files | dataset CSV + driveset CSV |

### 1.3 Compute (98 câu - Topic 3)

| Keyword | Pattern | Đáp án |
|---------|---------|--------|
| `availability set` + `allocation failure` | Stop ALL VMs | **C. Stop all three VMs** |
| `resize` + `availability set` | Deallocate entire set | Phải stop toàn bộ VM trong set |
| `attach data disk` + `least downtime` | Detach first | **C. Detach the data disk** |
| `platformFaultDomainCount` | Max value | **D. Max Value** |
| `platformUpdateDomainCount` | 20 | **B. 20** |
| `generalize` + `upload VHD` | `Add-AzVhd` | **B. Add-AzVhd** (NOT Add-AzVM) |
| `SetupComplete.cmd` | `%windir%\setup\scripts` | **A. SetupComplete.cmd** (NOT GPO) |
| `Custom Script Extension` | Post-deploy script | **A. Azure Custom Script Extension** |
| `DSC` | Desired State | Duy trì cấu hình nhất quán |
| `Redeploy` | Move to different host | **A. Yes** (Redeploy blade) |
| `maintenance` + `move host immediately` | Redeploy | NOT move subscription |
| `VMSS` + `NGINX` | Custom Script Extension | **A. Azure Custom Script Extension** |
| `Spot VM` | Low cost, evictable | Eviction policy: Deallocate/Delete |
| `Dedicated Host` | BYOL, compliance | Host group + physical server |
| `snapshot` | Point-in-time disk | KHÁC với generalized image |
| `Shared Image Gallery` | Multi-subscription sharing | Gallery → Definition → Version |

### 1.4 Virtual Networking (121 câu - Topic 4)

| Keyword | Pattern | Đáp án |
|---------|---------|--------|
| `Point-to-Site` + `remote workers` | P2S VPN | **C. Configure P2S VPN** |
| `Site-to-Site` + `on-premises` | S2S VPN | Site-to-Site VPN |
| `ExpressRoute` + `dedicated` | Private WAN | ExpressRoute |
| `VNet peering` + `address space` | NO overlap | Phải remove peering trước khi add |
| `Allow gateway transit` | Hub VNet has gateway | Hub bật, spoke dùng |
| `Use remote gateways` | Spoke uses hub gateway | Spoke bật |
| `P2S` + `cannot connect peered VNet` | Reinstall client | **A. Download & reinstall VPN client** |
| `SQL Always On` + `ILB listener` | Floating IP | **A. Enable Floating IP** (NOT session persistence) |
| `static internal IP` | Modify VM properties | **C. Modify VM properties in portal** |
| `5 VMs` + `same security rules` | 1 NSG, 5 NICs | **D. 1 NSG** / **A. 5 NICs** |
| `Load Balancer` + `inbound NAT` | Frontend IP first | **A. Frontend IP address** |
| `RDP` + `each VM via LB` | Inbound NAT rule | Tạo rule cho từng VM |
| `Application Gateway` + `SQL injection` | WAF | **Application Gateway WAF** |
| `Traffic Manager` | DNS-based global | DNS routing |
| `Front Door` | HTTP global + WAF | Anycast + Layer 7 |
| `NSG` + `priority` | Smaller = higher | Priority nhỏ thắng |
| `ASG` | Group NICs by role | Associate NIC với ASG |
| `UDR` + `NVA` | Virtual appliance + IP forwarding | Next hop = Virtual appliance |
| `Private Endpoint` | Private IP for PaaS | Private Link service |
| `Service Endpoint` | Subnet restriction | Giới hạn subnet access |
| `Virtual WAN` + `multiple branches` | Hub-spoke at scale | **B. 3 virtual hubs + 1 virtual WAN** |
| `Bastion` + `100 concurrent` | Standard SKU | Upgrade Basic → Standard |
| `Azure Firewall` | FQDN filtering | Layer 7 firewall |
| `DNS zone` + `auto-registration` | Registration VNet only | Chỉ VM trong registration VNet |
| `public DNS` + `resolvable from Internet` | Modify NS at registrar | Sửa NS record ở registrar |
| `delegate subdomain` | NS record | Tạo NS record |

### 1.5 Monitoring & Backup (150 câu - Topic 5)

| Keyword | Pattern | Đáp án |
|---------|---------|--------|
| `Azure Monitor` + `metrics` | Performance issues | **B. Azure Monitor** |
| `Activity Log` | Control plane changes | Ai làm gì, khi nào |
| `Log Analytics` + `KQL` | Query logs | Workspace + KQL syntax |
| `Diagnostic settings` | Send logs to... | Log Analytics / Storage / Event Hub |
| `Alert rule` + `Action group` | Notification | Email / SMS / Webhook / Function |
| `Network Watcher` + `IP flow` | NSG block check | **IP flow verify** |
| `Network Watcher` + `effective routes` | Route check | **Effective routes** |
| `Network Watcher` + `next hop` | Route decision | **Next hop** |
| `Network Watcher` + `packet capture` | Deep inspection | **Packet capture** |
| `Traffic Analytics` | NSG flow logs analysis | Cần flow logs + Log Analytics |
| `Service Health` | Azure platform outage | KHÁC Azure Monitor |
| `Advisor` + `underutilized VM` | Right-size | Cost recommendation |
| `Application Insights` + `availability` | Multi-step test | Web test |
| `Backup` + `Instant Restore` | Local snapshot | Fast restore |
| `Backup` + `ransomware` + `files` | Restore to any VM | **B. Any VM in subscription** |
| `Backup` + `ransomware` + `VM` | Restore new VM | **C. New Azure VM** |
| `Recovery Services vault` + `delete` | Stop backup first | Stop + Delete backup data |
| `Site Recovery` | DR replication | Replicate + Failover |
| `test failover` | Non-disruptive | Target VNet/subnet |
| `Update management` | Patch deployment | Automation account |
| `Automation runbook` + `schedule` | Monthly resize | Runbook + Schedule |

### 1.6 Case Studies (39 câu - Topic 6-16)

#### ADatum Corporation (Topic 4 Q117, Q121)
**Technical Requirements:**
- TLS for WebApp1
- Least privilege
- Required scope only
- Encryption scope (Scope1)
- Backup cont1 + share1 frequently
- Azure Disk Encryption + KEK

**Questions:**
- `certificate for WebApp1` → **B. Cert1 or Cert2** (wildcard cert + App Service plan compatible)
- `KEK for disk encryption` → **D. Set-AzVMDiskEncryptionExtension + Key1** (RSA key in Key Vault)
- `DCR for event ID 4648` → XPath query in DCR
- `stored access policies` → Max 5 per container
- `encryption scope` → Create before container
- `link Zone1 to VNet1` → Private DNS zone + VNet link permission

---

## PHẦN 2: DECISION TREES (Áp dụng nhanh)

### 2.1 Identity Decision Tree

```
Cần làm gì?
├─ Assign permission
│  ├─ Azure resource (VM/Storage/VNet) → Azure RBAC
│  │  ├─ Read only → Reader
│  │  ├─ Manage, no assign → Contributor
│  │  ├─ Manage + assign → Owner
│  │  └─ Only assign → User Access Administrator
│  └─ Entra ID (user/group) → Entra role
├─ Enforce compliance → Azure Policy
├─ Prevent deletion → CanNotDelete lock
├─ Prevent changes → ReadOnly lock
├─ MFA + untrusted → Conditional Access Grant control
├─ JIT admin access → PIM (Eligible → Activate)
└─ Password reset → SSPR (authentication methods)
```

### 2.2 Network Decision Tree

```
Kết nối gì?
├─ Single user/device remote → Point-to-Site VPN
├─ On-premises network → Site-to-Site VPN / ExpressRoute
├─ Multiple branches scale → Virtual WAN + Virtual Hub
├─ VNet ↔ VNet
│  ├─ Simple private → Peering (no overlap)
│  ├─ Share gateway → Gateway transit
│  └─ VPN gateway → VNet-to-VNet
├─ PaaS private → Private Endpoint
├─ PaaS subnet restrict → Service Endpoint
└─ Load balancing
   ├─ TCP/UDP L4 → Azure Load Balancer
   ├─ HTTP/HTTPS L7 → Application Gateway
   ├─ Global DNS → Traffic Manager
   └─ Global HTTP → Front Door
```

### 2.3 Compute Decision Tree

```
Cần gì?
├─ High availability
│  ├─ Host/rack failure → Availability Set (fault/update domains)
│  ├─ Datacenter failure → Availability Zone
│  └─ Identical VMs + autoscale → VMSS
├─ Provisioning
│  ├─ Upload VHD → Add-AzVhd
│  ├─ Create from image → Image / Compute Gallery
│  ├─ Post-deploy script → Custom Script Extension
│  ├─ Desired state → DSC
│  ├─ Ad-hoc → Run Command
│  └─ First-boot (on-prem) → SetupComplete.cmd
├─ Maintenance
│  ├─ Move host → Redeploy
│  ├─ Restart OS → Restart
│  └─ Resize → Deallocate (stop all in set)
└─ Cost
   ├─ Batch, tolerant → Spot VM
   └─ BYOL/compliance → Dedicated Host
```

### 2.4 Storage Decision Tree

```
Loại dữ liệu?
├─ Object/unstructured → Blob
├─ SMB/NFS share → Azure Files
├─ Message queue → Queue
└─ NoSQL key-value → Table

Bảo vệ?
├─ Accidental delete → Soft delete
├─ Versioning → Versioning
├─ Compliance/WORM → Immutable / Legal hold
└─ Encryption
   ├─ At rest → SSE (default) / CMK
   └─ In transit → HTTPS / TLS

Redundancy?
├─ Region only → LRS (cheap) / ZRS (zone)
├─ Geo-redundant → GRS / GZRS
└─ Read secondary → RA-GRS / RA-GZRS
```

---

## PHẦN 3: ANTI-PATTERN CHEAT SHEET (Cặp dễ nhầm)

| A | B | Chọn A khi | Chọn B khi |
|---|---|---|---|
| **Grant control** | Session control | Yêu cầu MFA/device | Giới hạn session (sign-in frequency) |
| **Add-AzVhd** | Add-AzVM / New-AzVM | Upload VHD file | Tạo VM mới |
| **SetupComplete.cmd** | Custom Script Extension | On-prem first-boot | Azure post-deploy |
| **Redeploy** | Move subscription | Move host (maintenance) | Change subscription |
| **Floating IP** | Session persistence | SQL Always On listener | Same client → same server |
| **Private Endpoint** | Service Endpoint | Private IP cho PaaS | Subnet restriction |
| **Virtual WAN** | Peering | Multi-branch hub-spoke | 2 VNet simple |
| **IP flow verify** | Modify NSG | CHECK if blocked | FIX the rule |
| **Service Health** | Azure Monitor | Azure platform issue | Your resource metrics |
| **Snapshot** | Generalized image | Point-in-time disk | Template for many VMs |
| **Soft delete** | Immutable | Recover deleted | Prevent modify/delete |
| **Spot VM** | Regular VM | Batch, cheap, evict-ok | Production critical |
| **SNI SSL** | IP SSL | Multiple certs | Dedicated IP |
| **Cluster Autoscaler** | HPA | Scale NODES | Scale PODS |
| **Azure CNI** | Kubenet | Pod gets VNet IP | Pod uses node IP |
| **PIM Eligible** | Active permanent | JIT, activate when needed | Always-on access |
| **SSPR** | MFA | Self reset password | Login authentication |
| **Delta sync** | Initial sync | Incremental changes | Full sync (rare) |
| **Recovery Services vault** | Backup | DR replication | Point-in-time backup |
| **Site Recovery** | Backup | Orchestrate failover | Restore point |

---

## PHẦN 4: ZOMBIE CORNER (Học vẹt có chủ đích)

> Các câu legacy từ 2018-2021, KHÔNG có logic Azure 2024.
> **Quy tắc:** Thấy keyword legacy → chọn đáp án học vẹt, đừng suy luận.

| Keyword Legacy | Đáp án bắt buộc |
|----------------|----------------|
| `Upload VHD` (câu cũ) | **Add-AzVhd** |
| `SetupComplete.cmd` | `%windir%\setup\scripts` |
| `Hyper-V on-prem` + `new VM script` | **SetupComplete.cmd** (NOT GPO) |
| `DirSync replicate immediately` | **Delta** (NOT Initial) |
| `Per-Auth → Per-Enabled` | **No** (portal/CLI/provider đều No) |
| `Static internal IP` (câu cũ) | **Modify VM properties in portal** |
| `platformUpdateDomainCount` | **20** |
| `platformFaultDomainCount` | **Max Value** |
| `Co-administrator` | **Subscription** (NOT RG/VM) |
| `New-AzureADUser` for guest | **No** (dùng Invitation) |
| `Bulk create user` for guest | **No** (dùng Invitation) |

---

## PHẦN 5: DEPENDENCY CHECKLIST (Trước khi chọn đáp án)

### 5.1 Phải làm TRƯỚC
| Muốn làm | Phải làm trước |
|----------|----------------|
| Delete Recovery Services vault | Stop backup + Delete backup data |
| Move managed disk | Detach from VM |
| Query logs | Diagnostic settings + Log Analytics |
| Traffic Analytics | NSG flow logs |
| Private Endpoint | VNet + Subnet |
| Service Endpoint | Subnet configuration |
| Azure Backup | Recovery Services vault |
| Site Recovery | Enable replication |
| RBAC access | Correct scope (MG/Sub/RG/Resource) |
| Managed Identity access | Enable MI + Assign role |
| CMK storage | Key Vault + Permission |
| Files AD auth | AD DS / Entra DS configured |
| P2S after peering | Reinstall VPN client |
| Inbound NAT rule | Frontend IP address |
| Scale up slot | App Service plan tier |
| Custom domain verify | DNS record (TXT/CNAME/NS) |
| Encryption scope | Create before container |
| Image share multi-sub | Compute Gallery (NOT managed image) |

### 5.2 Sequence bắt buộc
```
1. Deploy resource
   Resource group → VNet/Subnet/IP → NIC/VM → NSG/Route/Backup

2. Identity access
   Enable managed identity → Assign role → Use token

3. Custom domain
   Add domain → Create TXT/MX/CNAME/NS → Verify → Use

4. File Sync
   Storage Sync Service → Sync group + cloud endpoint → Install agent → Register server → Server endpoint

5. VNet peering + address space change
   Remove peering → Add address space → Recreate peering
```

---

## PHẦN 6: PORTAL NAVIGATION (Click vào đâu)

| Cần làm | Portal path |
|---------|-------------|
| Resize VM | Virtual Machine → Size |
| Stop/Start/Redeploy | Virtual Machine → Stop/Start/Redeploy |
| Add/Detach Disk | Virtual Machine → Disks |
| Enable Managed Identity | Virtual Machine → Identity |
| View ARM deployment | Resource Group → Deployments |
| Assign RBAC | Resource → Access control (IAM) |
| Assign License | Entra ID → Licenses |
| Reset password | Entra ID → Users → Reset password |
| Create Alert | Monitor → Alerts |
| View Activity Log | Monitor → Activity Log |
| Diagnostic settings | Resource → Diagnostic settings |
| Backup VM | Recovery Services vault → Backup |
| Restore | Recovery Services vault → Backup items |
| Delete vault | Stop backup → Delete data → Delete vault |
| Configure NSG | NIC / Subnet → Network security group |
| Configure Route | Route table → Routes |
| Peering VNet | Virtual Network → Peerings |
| Private Endpoint | Storage/SQL → Networking |
| Service Endpoint | Subnet → Service endpoints |

---

## PHẦN 7: YES/NO SERIES MAP (Biến thể cùng scenario)

### 7.1 Conditional Access (T1-Q2,3,4)
- MFA page user settings → **No**
- Session control → **No**
- **Grant control** → **Yes** ✓

### 7.2 MFA Per-Auth → Per-Enabled (T1-Q6,7,8)
- Portal → **No**
- CLI → **No**
- New provider → **No**
- (Tất cả đều No)

### 7.3 DirSync replicate (T1-Q9,10,11)
- Initial sync → **No**
- AD Sites & Services → **No**
- Restart NetLogon → **No**
- (Hidden: **Delta sync** → Yes)

### 7.4 ARM template review (T1-Q13,14,15)
- VM blade → **No**
- **Resource Group blade** → **Yes** ✓
- Container blade → **No**

### 7.5 P2S + peering (T1-Q24,25,26)
- Allow transit on VNetA → **No**
- Allow transit on VNetB → **No**
- **Reinstall VPN client** → **Yes** ✓

### 7.6 SQL Always On ILB (T1-Q28,29,30)
- HTTP probe 1433 → **No**
- Session persistence → **No**
- **Enable Floating IP** → **Yes** ✓

### 7.7 Guest bulk (T1-Q38,39,40)
- New-AzureADUser → **No**
- Bulk create user → **No**
- **New-AzureADMSInvitation** → **Yes** ✓

### 7.8 VM maintenance (T4-Q118,119,120)
- Move subscription → **No**
- **Redeploy** → **Yes** ✓
- One-time update → **No**

---

## PHẦN 8: CASE STUDY CHEAT SHEET

### 8.1 ADatum Corporation
**Requirements cần nhớ:**
- TLS → Certificate compatible với App Service
- Least privilege → Role hẹp nhất
- Scope → Chỉ gán đúng scope cần
- Encryption scope → Tạo TRƯỚC container
- Backup frequently → Enhanced policy (multi-backup/day)
- KEK → RSA key trong Key Vault + Set-AzVMDiskEncryptionExtension
- DCR event 4648 → XPath query
- Stored access policies → Max 5 per container

**Common questions:**
- Certificate → Wildcard cert + App Service compatible
- KEK → RSA key + Set-AzVMDiskEncryptionExtension
- Encryption scope → Create before container
- Backup frequency → Enhanced policy

### 8.2 Contoso (các case khác)
- VNet peering + address space → Remove peering first
- Gateway transit → Hub has gateway, spoke uses
- NSG rules → Priority smaller wins
- Backup vault delete → Stop backup first

---

## PHẦN 9: CMDLET CHEAT SHEET

### 9.1 Azure PowerShell
```powershell
# VM
New-AzVM                          # Create VM
Add-AzVhd                         # Upload VHD (NOT create VM)
Set-AzVMOperatingSystem           # Generalize
Get-AzVM                          # List VMs
Start-AzVM / Stop-AzVM            # Start/Stop
Restart-AzVM                      # Restart
Update-AzVM                       # Update config
Remove-AzVM                       # Delete

# Disk
Add-AzVMDataDisk                  # Attach disk
Remove-AzVMDataDisk               # Detach disk
Set-AzVMDiskEncryptionExtension   # Enable encryption (KEK)

# Network
New-AzVirtualNetwork              # Create VNet
New-AzVirtualNetworkPeering       # Peer VNet
New-AzNetworkSecurityGroup        # Create NSG
New-AzNetworkSecurityRule         # Add NSG rule
New-AzRouteTable                  # Create route table
New-AzRoute                       # Add route

# Storage
New-AzStorageAccount              # Create storage
Set-AzStorageAccount              # Update storage
New-AzStorageContainer            # Create container
New-AzStorageShare                # Create file share

# Identity
New-AzureADMSInvitation           # Invite guest (NOT New-AzureADUser)
Start-ADSyncSyncCycle -PolicyType Delta  # Force sync (NOT Initial)
```

### 9.2 Azure CLI
```bash
# VM
az vm create                      # Create VM
az vm deallocate                  # Deallocate
az vm start / stop                # Start/Stop
az vm restart                     # Restart
az vm run-command invoke          # Run script

# Storage
az storage blob copy start        # Copy blob
azcopy copy --recursive           # Copy folder

# Network
az network vnet peering create    # Peer VNet
az network nsg rule create        # NSG rule
```

---

## PHẦN 10: FINAL CHECKLIST (Trước khi thi)

### 10.1 5 bước làm mỗi câu
1. **Đọc keyword** → map pattern (§1)
2. **Tìm constraint** → least privilege / min cost / min effort / min downtime
3. **Check dependency** → đã làm prerequisite chưa (§5)
4. **Apply decision tree** → §2
5. **Verify anti-pattern** → không nhầm cặp (§3)

### 10.2 Red flags (cảnh báo)
- Thấy **2012 R2 / Hyper-V / DirSync / Add-AzVhd** → Zombie corner (§4)
- Thấy **Yes/No series** → Check family map (§7)
- Thấy **Case study** → Đọc requirements trước (§8)
- Thấy **Drag & Drop** → Nhớ 4 sequences (§5.2)
- Thấy **Hotspot** → Portal navigation (§6)

### 10.3 Time management
- Multiple choice: 60-90 seconds/câu
- Yes/No: 30-45 seconds/câu
- Case study: 5-10 phút/case (không time limit riêng)
- Drag & Drop: 2-3 phút/câu
- Hotspot: 2-3 phút/câu

---

## KẾT LUẬN

**File này cover 100% 606 câu trong output.md:**
- ✓ 40 câu Identity & Governance (Topic 1)
- ✓ 114 câu Storage (Topic 2)
- ✓ 98 câu Compute (Topic 3)
- ✓ 121 câu Virtual Networking (Topic 4)
- ✓ 150 câu Monitoring & Backup (Topic 5)
- ✓ 39 câu Case Studies (Topic 6-16)

**Cách sử dụng:**
1. Đọc **Phần 1: Keyword Mapping** đầu tiên → biết pattern cho từng keyword
2. Khi gặp câu hỏi → áp dụng **Phần 2: Decision Tree** → chọn nhanh
3. Nếu phân vân → check **Phần 3: Anti-Pattern** → không nhầm cặp
4. Câu legacy → **Phần 4: Zombie Corner** → học vẹt có chủ đích
5. Trước khi chọn → **Phần 5: Dependency Checklist** → không thiếu bước
6. Case study → **Phần 8: Case Study Cheat Sheet** → nhớ requirements

**Kết quả mong đợi:** Đọc xong file này + làm thử 2-3 đề practice = **pass AZ-104 với điểm >800**.

Chúc bạn thi tốt! 🚀