# Syzygy

*Türkçe açıklama aşağıdadır. / Turkish description below.*

## English

A small Windows tool that finds duplicate images.

It scans its folder and all subfolders and finds identical images, including copies that were rotated (90/180/270), mirrored, resized, recompressed or converted to another format.

**It never deletes, modifies or moves any file.** It only creates shortcuts (.lnk) in an `eslesenler` ("matches") folder. The decision to delete is entirely yours.

Supported formats: jpg, jpeg, png, webp, bmp, gif, tif, tiff

### Usage

1. Download [`Syzygy.cmd`](Syzygy.cmd).
2. Put it in the folder with your images.
3. Double-click it.

Results are grouped in two subfolders inside `eslesenler`:
- **Tam Eşleşmeler** (full matches): strong matches
- **Yarım Eşleşmeler** (partial matches): possible matches you should check

If WebP files cannot be opened, install "WebP Image Extensions" from the Microsoft Store.

### Download options

- [`Syzygy.cmd`](Syzygy.cmd): ready-to-run file
- [`Syzygy.txt`](Syzygy.txt): the same code as a text file. Rename it to `.cmd` to use it.
- Or copy the code at the bottom of this page into a text file and save it as `Syzygy.cmd`.

The program's messages are in Turkish.

---

## Türkçe

Aynı resimleri bulan küçük bir Windows aracı.

Bulunduğu klasör ve alt klasörlerdeki aynı resimleri bulur: döndürülmüş (90/180/270), aynalanmış, yeniden boyutlandırılmış, yeniden sıkıştırılmış veya farklı formata çevrilmiş kopyaları da yakalar.

**Hiçbir dosyayı silmez, değiştirmez, taşımaz.** Sadece `eslesenler` klasörüne kısayollar (.lnk) oluşturur. Silme kararı tamamen sizindir.

Desteklenen formatlar: jpg, jpeg, png, webp, bmp, gif, tif, tiff

### Kullanım

1. [`Syzygy.cmd`](Syzygy.cmd) dosyasını indirin.
2. Resimlerin olduğu klasöre koyun.
3. Çift tıklayın.

Sonuçlar `eslesenler` klasöründe iki alt klasörde toplanır:
- **Tam Eşleşmeler**: güçlü eşleşmeler
- **Yarım Eşleşmeler**: kontrol etmeniz gereken olası eşleşmeler

WebP dosyaları açılamazsa Microsoft Store'dan "WebP Image Extensions" kurun.

### İndirme seçenekleri

- [`Syzygy.cmd`](Syzygy.cmd): doğrudan çalıştırılabilir dosya
- [`Syzygy.txt`](Syzygy.txt): aynı kod, metin dosyası olarak. Uzantısını `.cmd` yaparak kullanabilirsiniz.
- Ya da aşağıdaki kodu kopyalayıp bir metin dosyasına yapıştırın ve `Syzygy.cmd` adıyla kaydedin.

---

## Kod / Code

```powershell
<# :
@echo off
title Syzygy
setlocal
set "SCRIPT_FILE=%~f0"
set "SCRIPT_DIR=%~dp0"
powershell -NoProfile -ExecutionPolicy Bypass -Command "$code = [IO.File]::ReadAllText($env:SCRIPT_FILE); & ([ScriptBlock]::Create($code))"
echo.
pause
endlocal
exit /b
#>
# =====================================================================
#
#   SYZYGY
#   Ayni resimleri bulur.
#
#   Yazan : Tetra
#
# ---------------------------------------------------------------------
#  Bulundugu klasor ve alt klasorlerdeki ayni resimleri bulur.
#  Dondurulmus (90/180/270), aynalanmis, yeniden boyutlandirilmis,
#  yeniden sikistirilmis, farkli formata cevrilmis kopyalari yakalar.
#  Hicbir dosyayi silmez, degistirmez, tasimaz.
#  Sadece "eslesenler" klasorune kisayol (.lnk) uretir.
#  Silme karari tamamen kullanicinindir.
#
#  Kullanim: Bu dosyayi resimlerin oldugu klasore koyun, cift tiklayin.
# =====================================================================

# ---------------- AYARLAR ----------------
$ThreadCount = 0        # 0 = otomatik (mantiksal cekirdek - 1). Ust sinir da budur.
$MaxSide     = 64       # Decode sirasinda uzun kenarin piksel boyutu.
$ChunkSize   = 200      # Ilerleme bildirimi araligi (dosya).
$MaxDistA    = 6        # aHash icin izin verilen en fazla bit farki (81 bit).
$MaxDistD    = 7        # dHash icin izin verilen en fazla bit farki (72 bit).
$AspectTol   = 0.06     # En-boy orani toleransi (uzun/kisa kenar).
# -----------------------------------------

$ErrorActionPreference = 'Stop'
$sw = [System.Diagnostics.Stopwatch]::StartNew()

$Root = $env:SCRIPT_DIR
if ([string]::IsNullOrWhiteSpace($Root)) { $Root = $PSScriptRoot }
if ([string]::IsNullOrWhiteSpace($Root)) { $Root = (Get-Location).Path }
$Root = $Root.TrimEnd('\')

$maxThreads = [Math]::Max(1, [Environment]::ProcessorCount - 1)
if ($ThreadCount -lt 1 -or $ThreadCount -gt $maxThreads) { $ThreadCount = $maxThreads }

$Exts = @{ '.jpg'=1; '.jpeg'=1; '.png'=1; '.webp'=1; '.bmp'=1; '.gif'=1; '.tiff'=1; '.tif'=1 }
$OutName = 'eslesenler'

Write-Host ''
Write-Host '  ____                                '
Write-Host ' / ___| _   _ _____   _  __ _ _   _  '
Write-Host ' \___ \| | | |_  / | | |/ _` | | | | '
Write-Host '  ___) | |_| |/ /| |_| | (_| | |_| | '
Write-Host ' |____/ \__, /___|\__, |\__, |\__, | '
Write-Host '        |___/     |___/ |___/ |___/  '
Write-Host ''
Write-Host ' Ayni resimleri bulur.   Yazan: Tetra'
Write-Host ''
Write-Host ("Klasor      : {0}" -f $Root)
Write-Host ("Is parcacigi: {0}" -f $ThreadCount)
Write-Host ''

# ---------------- C# YARDIMCI (WIC decode + hash + esleme) ----------------
Add-Type -AssemblyName PresentationCore, WindowsBase | Out-Null

$csharp = @'
using System;
using System.IO;
using System.Text;
using System.Collections.Generic;
using System.Threading.Tasks;
using System.Runtime.InteropServices;
using System.Runtime.InteropServices.ComTypes;
using System.Windows.Media;
using System.Windows.Media.Imaging;

public class ImgResult
{
    public int Index;
    public string Error;
    public int HResult;
}

[ComImport, Guid("000214F9-0000-0000-C000-000000000046"), InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IShellLinkW
{
    void GetPath([Out, MarshalAs(UnmanagedType.LPWStr)] StringBuilder pszFile, int cch, IntPtr pfd, uint fFlags);
    void GetIDList(out IntPtr ppidl);
    void SetIDList(IntPtr pidl);
    void GetDescription([Out, MarshalAs(UnmanagedType.LPWStr)] StringBuilder pszName, int cch);
    void SetDescription([MarshalAs(UnmanagedType.LPWStr)] string pszName);
    void GetWorkingDirectory([Out, MarshalAs(UnmanagedType.LPWStr)] StringBuilder pszDir, int cch);
    void SetWorkingDirectory([MarshalAs(UnmanagedType.LPWStr)] string pszDir);
    void GetArguments([Out, MarshalAs(UnmanagedType.LPWStr)] StringBuilder pszArgs, int cch);
    void SetArguments([MarshalAs(UnmanagedType.LPWStr)] string pszArgs);
    void GetHotkey(out short pwHotkey);
    void SetHotkey(short wHotkey);
    void GetShowCmd(out int piShowCmd);
    void SetShowCmd(int iShowCmd);
    void GetIconLocation([Out, MarshalAs(UnmanagedType.LPWStr)] StringBuilder pszIconPath, int cch, out int piIcon);
    void SetIconLocation([MarshalAs(UnmanagedType.LPWStr)] string pszIconPath, int iIcon);
    void SetRelativePath([MarshalAs(UnmanagedType.LPWStr)] string pszPathRel, uint dwReserved);
    void Resolve(IntPtr hwnd, uint fFlags);
    void SetPath([MarshalAs(UnmanagedType.LPWStr)] string pszFile);
}

[ComImport, Guid("00021401-0000-0000-C000-000000000046")]
public class ShellLinkCo { }

// Kisayol: hedef IDList olarak verilir (SetPath'in % ortam degiskeni genisletmesi ve
// 260 karakter kesmesi devreye girmez). IDList uretilemezse SetPath'e dusulur.
public static class Lnk
{
    [DllImport("shell32.dll", CharSet = CharSet.Unicode)]
    static extern IntPtr ILCreateFromPathW(string pszPath);
    [DllImport("shell32.dll")]
    static extern void ILFree(IntPtr pidl);

    public static void Create(string lnkPath, string target)
    {
        var link = (IShellLinkW)new ShellLinkCo();
        try
        {
            IntPtr pidl = ILCreateFromPathW(target);
            if (pidl != IntPtr.Zero)
            {
                try { link.SetIDList(pidl); } finally { ILFree(pidl); }
            }
            else link.SetPath(target);
            ((IPersistFile)link).Save(lnkPath, false);
        }
        finally { Marshal.ReleaseComObject(link); }
    }
}

public static class ImgHash
{
    // Sigs[i] = 8 D4 varyanti x 6 ulong: [A lo, A hi, DH lo, DH hi, DV lo, DV hi]
    // A  = aHash (81 bit), DH = yatay dHash (72 bit), DV = dikey dHash (72 bit)
    public static ulong[][] Sigs;
    public static double[] AR;
    public static int MaxA = 8;
    public static int MaxD = 7;
    public static double ArTol = 0.06;

    public static void Init(int n, int maxA, int maxD, double arTol)
    {
        Sigs = new ulong[n][];
        AR = new double[n];
        MaxA = maxA; MaxD = maxD; ArTol = arTol;
    }

    public static ImgResult[] Process(string[] paths, int[] indexes, int threads, int maxSide)
    {
        var res = new ImgResult[paths.Length];
        var opts = new ParallelOptions();
        opts.MaxDegreeOfParallelism = threads < 1 ? 1 : threads;
        Parallel.For(0, paths.Length, opts, delegate(int i) { res[i] = One(paths[i], indexes[i], maxSide); });
        return res;
    }

    static ImgResult One(string path, int idx, int maxSide)
    {
        var r = new ImgResult();
        r.Index = idx;
        try
        {
            byte[] data = File.ReadAllBytes(path);
            int w, h;
            using (var ms = new MemoryStream(data, false))
            {
                var dec = BitmapDecoder.Create(ms, BitmapCreateOptions.DelayCreation, BitmapCacheOption.None);
                var f0 = dec.Frames[0];
                w = f0.PixelWidth; h = f0.PixelHeight;
            }
            if (w < 1 || h < 1) throw new Exception("bos goruntu");
            double ratio = w >= h ? (double)w / h : (double)h / w;

            int[] m;
            using (var ms = new MemoryStream(data, false))
            {
                var bi = new BitmapImage();
                bi.BeginInit();
                bi.CacheOption = BitmapCacheOption.OnLoad;
                bi.CreateOptions = BitmapCreateOptions.IgnoreColorProfile;
                bi.StreamSource = ms;
                if (w >= h) bi.DecodePixelWidth = Math.Min(maxSide, w);
                else        bi.DecodePixelHeight = Math.Min(maxSide, h);
                bi.EndInit();
                bi.Freeze();
                var conv = new FormatConvertedBitmap(bi, PixelFormats.Pbgra32, null, 0);
                conv.Freeze();
                m = ToGrid(conv);
            }
            data = null;

            // D4 varyantlari: 0..3 dondurmeler, 4..7 aynali dondurmeler
            var sig = new ulong[48];
            int[] v = m;
            for (int g = 0; g < 8; g++)
            {
                if (g == 4) v = FlipH(m);
                else if (g > 0) v = Rot90(v);
                AHash(v, sig, g * 6);
                DHashH(v, sig, g * 6 + 2);
                DHashV(v, sig, g * 6 + 4);
            }
            Sigs[idx] = sig;
            AR[idx] = ratio;
        }
        catch (Exception ex)
        {
            r.Error = ex.Message;
            r.HResult = ex.HResult;
        }
        return r;
    }

    // Pbgra32 (siyah zemine bindirilmis) -> BT.709 gri -> 9x9 alan ortalamasi
    static int[] ToGrid(BitmapSource src)
    {
        int dw = src.PixelWidth, dh = src.PixelHeight;
        int stride = dw * 4;
        var px = new byte[stride * dh];
        src.CopyPixels(px, stride, 0);
        var m = new int[81];
        for (int by = 0; by < 9; by++)
        {
            int y0 = Math.Min(by * dh / 9, dh - 1);
            int y1 = Math.Min(Math.Max((by + 1) * dh / 9, y0 + 1), dh);
            for (int bx = 0; bx < 9; bx++)
            {
                int x0 = Math.Min(bx * dw / 9, dw - 1);
                int x1 = Math.Min(Math.Max((bx + 1) * dw / 9, x0 + 1), dw);
                double sum = 0; int n = 0;
                for (int y = y0; y < y1; y++)
                {
                    int row = y * stride;
                    for (int x = x0; x < x1; x++)
                    {
                        int o = row + x * 4;
                        sum += 0.0722 * px[o] + 0.7152 * px[o + 1] + 0.2126 * px[o + 2];
                        n++;
                    }
                }
                m[by * 9 + bx] = (int)Math.Round(sum / n);
            }
        }
        return m;
    }

    static int[] Rot90(int[] m)
    {
        var o = new int[81];
        for (int y = 0; y < 9; y++) for (int x = 0; x < 9; x++) o[y * 9 + x] = m[(8 - x) * 9 + y];
        return o;
    }

    static int[] FlipH(int[] m)
    {
        var o = new int[81];
        for (int y = 0; y < 9; y++) for (int x = 0; x < 9; x++) o[y * 9 + x] = m[y * 9 + (8 - x)];
        return o;
    }

    static void SetBit(ulong[] s, int off, int bit)
    {
        s[off + (bit >> 6)] |= 1UL << (bit & 63);
    }

    static void AHash(int[] m, ulong[] s, int off)
    {
        int sum = 0;
        for (int i = 0; i < 81; i++) sum += m[i];
        for (int i = 0; i < 81; i++) if (m[i] * 81 > sum) SetBit(s, off, i);
    }

    static void DHashH(int[] m, ulong[] s, int off)
    {
        int b = 0;
        for (int y = 0; y < 9; y++)
            for (int x = 0; x < 8; x++, b++)
                if (m[y * 9 + x + 1] > m[y * 9 + x]) SetBit(s, off, b);
    }

    static void DHashV(int[] m, ulong[] s, int off)
    {
        int b = 0;
        for (int y = 0; y < 8; y++)
            for (int x = 0; x < 9; x++, b++)
                if (m[(y + 1) * 9 + x] > m[y * 9 + x]) SetBit(s, off, b);
    }

    static int Pop(ulong x)
    {
        x = x - ((x >> 1) & 0x5555555555555555UL);
        x = (x & 0x3333333333333333UL) + ((x >> 2) & 0x3333333333333333UL);
        x = (x + (x >> 4)) & 0x0F0F0F0F0F0F0F0FUL;
        return (int)((x * 0x0101010101010101UL) >> 56);
    }

    static int Ham(ulong[] a, int ao, ulong[] b, int bo)
    {
        return Pop(a[ao] ^ b[bo]) + Pop(a[ao + 1] ^ b[bo + 1]);
    }

    // i'nin 8 varyanti ile j'nin temel yonu karsilastirilir; en iyi yonun sinyal sayisi (0..3) doner.
    // aHash tek basina kanit sayilmaz (duz zeminli resimlerde yaniltici); en az bir dHash ekseni tutmali.
    public static int Score(int i, int j)
    {
        var a = Sigs[i]; var b = Sigs[j];
        if (a == null || b == null) return 0;
        if (Math.Abs(AR[i] - AR[j]) > ArTol) return 0;
        int best = 0;
        for (int g = 0; g < 8; g++)
        {
            int o = g * 6;
            int s = 0;
            if (Ham(a, o + 2, b, 2) <= MaxD) s++;
            if (Ham(a, o + 4, b, 4) <= MaxD) s++;
            if (s > 0 && Ham(a, o, b, 0) <= MaxA) s++;
            if (s > best) { best = s; if (best == 3) break; }
        }
        return best;
    }

    static int Chunk(ulong[] s, int off, int start, int len)
    {
        int v = 0;
        for (int k = 0; k < len; k++)
        {
            int bit = start + k;
            if (((s[off + (bit >> 6)] >> (bit & 63)) & 1UL) != 0) v |= 1 << k;
        }
        return v;
    }

    // Guvercin yuvasi: 81/72 bit 9 parcaya bolunur; mesafe <= 8 ise en az bir parca birebir esittir.
    // Her hash tipi ve parca icin ayri sozluk; aday bulma sozluk lookup'i ile yapilir.
    public static int[] FindEdges(int[] order)
    {
        var dicts = new Dictionary<int, List<int>>[27];
        for (int d = 0; d < 27; d++) dicts[d] = new Dictionary<int, List<int>>();
        var edges = new List<int>();
        var seen = new HashSet<int>();
        int[] lens = { 9, 8, 8 };   // parca uzunluklari: A 9x9, DH 9x8, DV 9x8

        foreach (int i in order)
        {
            var s = Sigs[i];
            if (s == null) continue;
            seen.Clear();
            for (int g = 0; g < 8; g++)
            {
                for (int t = 0; t < 3; t++)
                {
                    int off = g * 6 + t * 2;
                    for (int c = 0; c < 9; c++)
                    {
                        int key = Chunk(s, off, c * lens[t], lens[t]);
                        List<int> lst;
                        if (dicts[t * 9 + c].TryGetValue(key, out lst))
                            foreach (int j in lst) seen.Add(j);
                    }
                }
            }
            foreach (int j in seen)
            {
                int sc = Score(i, j);
                if (sc > 0) { edges.Add(i); edges.Add(j); edges.Add(sc); }
            }
            // Temel yon (g=0) indekse eklenir
            for (int t = 0; t < 3; t++)
            {
                int off = t * 2;
                for (int c = 0; c < 9; c++)
                {
                    int key = Chunk(s, off, c * lens[t], lens[t]);
                    List<int> lst;
                    var d = dicts[t * 9 + c];
                    if (!d.TryGetValue(key, out lst)) { lst = new List<int>(); d[key] = lst; }
                    lst.Add(i);
                }
            }
        }
        return edges.ToArray();
    }

    public static void Clear() { Sigs = null; AR = null; }
}
'@

if (-not ('ImgHash' -as [type])) {
    Add-Type -TypeDefinition $csharp -ReferencedAssemblies 'PresentationCore', 'WindowsBase', 'System.Xaml' | Out-Null
}

# ---------------- 1. TARAMA ----------------
function Get-ImageFiles([string]$root, [string]$outPrefix, [System.Collections.Generic.List[string]]$dirErrors)
{
    $list  = New-Object 'System.Collections.Generic.List[System.IO.FileInfo]'
    $stack = New-Object 'System.Collections.Generic.Stack[string]'
    $stack.Push($root)
    $hidden  = [System.IO.FileAttributes]::Hidden
    $reparse = [System.IO.FileAttributes]::ReparsePoint
    while ($stack.Count -gt 0) {
        $dir = $stack.Pop()
        try {
            $di    = New-Object System.IO.DirectoryInfo $dir
            $subs  = $di.GetDirectories()
            $files = $di.GetFiles()
        } catch { $dirErrors.Add($dir); continue }
        foreach ($d in $subs) {
            if (($d.Attributes -band $hidden) -ne 0) { continue }
            if (($d.Attributes -band $reparse) -ne 0) { continue }
            if ($d.Parent.FullName.TrimEnd('\') -eq $root -and $d.Name.StartsWith($outPrefix, [StringComparison]::OrdinalIgnoreCase)) { continue }
            $stack.Push($d.FullName)
        }
        foreach ($f in $files) {
            if (($f.Attributes -band $hidden) -ne 0) { continue }
            if (($f.Attributes -band $reparse) -ne 0) { continue }
            if (-not $Exts.ContainsKey($f.Extension.ToLowerInvariant())) { continue }
            $list.Add($f)
        }
    }
    $arr = $list.ToArray()
    [Array]::Sort($arr, [System.Comparison[System.IO.FileInfo]]{ param($a, $b) [string]::CompareOrdinal($a.FullName, $b.FullName) })
    return ,$arr
}

$dirErrors = New-Object 'System.Collections.Generic.List[string]'
Write-Host 'Klasorler taraniyor...'
$files = Get-ImageFiles $Root $OutName $dirErrors
$N = $files.Length
Write-Host ("Bulunan resim dosyasi: {0}" -f $N)
if ($N -lt 2) {
    Write-Host 'Karsilastirilacak en az 2 resim gerekli. Cikiliyor.'
    return
}

# ---------------- 2. BYTE-AYNI ON ELEME ----------------
Write-Host 'Byte-ayni dosyalar kontrol ediliyor...'
$rep = New-Object 'int[]' $N            # rep[i] = i'nin temsilcisi (byte-ayni kumenin ilk uyesi)
for ($i = 0; $i -lt $N; $i++) { $rep[$i] = $i }

$bySize = New-Object 'System.Collections.Generic.Dictionary[long, System.Collections.Generic.List[int]]'
for ($i = 0; $i -lt $N; $i++) {
    $len = $files[$i].Length
    if (-not $bySize.ContainsKey($len)) { $bySize[$len] = New-Object 'System.Collections.Generic.List[int]' }
    $bySize[$len].Add($i)
}

$sha = [System.Security.Cryptography.SHA256]::Create()
$shaErrors = New-Object 'System.Collections.Generic.List[int]'
$identicalSets = 0
foreach ($kv in $bySize.GetEnumerator()) {
    if ($kv.Value.Count -lt 2) { continue }
    $byHash = New-Object 'System.Collections.Generic.Dictionary[string, int]'
    foreach ($i in $kv.Value) {
        try {
            $fs = [System.IO.File]::Open($files[$i].FullName, 'Open', 'Read', 'Read')
            try { $hx = [BitConverter]::ToString($sha.ComputeHash($fs)) } finally { $fs.Dispose() }
        } catch { $shaErrors.Add($i); continue }
        if ($byHash.ContainsKey($hx)) {
            $rep[$i] = $byHash[$hx]
        } else {
            $byHash[$hx] = $i
        }
    }
    foreach ($v in $byHash.Values) {
        $cnt = 0
        foreach ($i in $kv.Value) { if ($rep[$i] -eq $v) { $cnt++ } }
        if ($cnt -gt 1) { $identicalSets++ }
    }
}
$sha.Dispose()
$bySize = $null

$repList = New-Object 'System.Collections.Generic.List[int]'
for ($i = 0; $i -lt $N; $i++) { if ($rep[$i] -eq $i) { $repList.Add($i) } }
Write-Host ("Byte-ayni kume: {0}  |  Decode edilecek: {1}" -f $identicalSets, $repList.Count)

# ---------------- 3. DECODE + HASH ----------------
Write-Host 'Resimler analiz ediliyor...'
[ImgHash]::Init($N, $MaxDistA, $MaxDistD, $AspectTol)
$ok = New-Object 'bool[]' $N
$skipped = New-Object 'System.Collections.Generic.List[object]'   # (index, reason)
$webpCodecMissing = 0

$total = $repList.Count
$done = 0
for ($start = 0; $start -lt $total; $start += $ChunkSize) {
    $count = [Math]::Min($ChunkSize, $total - $start)
    $paths = New-Object 'string[]' $count
    $idxs  = New-Object 'int[]' $count
    for ($k = 0; $k -lt $count; $k++) {
        $idxs[$k]  = $repList[$start + $k]
        $paths[$k] = $files[$idxs[$k]].FullName
    }
    $results = [ImgHash]::Process($paths, $idxs, $ThreadCount, $MaxSide)
    foreach ($r in $results) {
        if ($null -ne $r.Error) {
            $reason = $r.Error
            if ($files[$r.Index].Extension -ieq '.webp' -and ($r.HResult -eq -2003292287 -or $r.Error -match 'component|bilesen')) {
                $reason = 'WebP codec yok'
                $webpCodecMissing++
            }
            $skipped.Add(@($r.Index, $reason))
            continue
        }
        $ok[$r.Index] = $true
    }
    $done += $count
    Write-Host ("  {0} / {1}" -f $done, $total)
}
$results = $null; $paths = $null; $idxs = $null

# Byte-ayni uyeler temsilcinin durumunu alir
for ($i = 0; $i -lt $N; $i++) { if ($rep[$i] -ne $i) { $ok[$i] = $ok[$rep[$i]] } }

# ---------------- 4. ESLEME + UNION-FIND ----------------
Write-Host 'Eslesmeler araniyor...'
$parent = New-Object 'int[]' $N
for ($i = 0; $i -lt $N; $i++) { $parent[$i] = $i }
function Find-Root([int]$x) {
    while ($parent[$x] -ne $x) { $parent[$x] = $parent[$parent[$x]]; $x = $parent[$x] }
    return $x
}
function Union-Set([int]$a, [int]$b) {
    $ra = Find-Root $a; $rb = Find-Root $b
    if ($ra -ne $rb) { if ($ra -lt $rb) { $parent[$rb] = $ra } else { $parent[$ra] = $rb } }
}

$edges = [ImgHash]::FindEdges($repList.ToArray())
for ($e = 0; $e -lt $edges.Length; $e += 3) { Union-Set $edges[$e] $edges[$e + 1] }
$edgeCount = [int]($edges.Length / 3)
$edges = $null
# Byte-ayni uyeleri temsilciye bagla
for ($i = 0; $i -lt $N; $i++) { if ($rep[$i] -ne $i -and $ok[$i]) { Union-Set $i $rep[$i] } }

# ---------------- 5. GRUPLAR + SKOR ----------------
$groupsByRoot = New-Object 'System.Collections.Generic.Dictionary[int, System.Collections.Generic.List[int]]'
for ($i = 0; $i -lt $N; $i++) {
    if (-not $ok[$i]) { continue }
    $g = Find-Root $i
    if (-not $groupsByRoot.ContainsKey($g)) { $groupsByRoot[$g] = New-Object 'System.Collections.Generic.List[int]' }
    $groupsByRoot[$g].Add($i)
}

$groups = New-Object 'System.Collections.Generic.List[object]'   # her biri: @{ Members=[int[]]; Score=int }
foreach ($kv in $groupsByRoot.GetEnumerator()) {
    $members = $kv.Value
    if ($members.Count -lt 2) { continue }
    # Skor = gruptaki en zayif ciftin sinyal sayisi; yalnizca temsilciler uzerinden
    $reps = New-Object 'System.Collections.Generic.List[int]'
    foreach ($m in $members) { if ($rep[$m] -eq $m) { $reps.Add($m) } }
    $score = 3
    for ($x = 0; $x -lt $reps.Count -and $score -gt 1; $x++) {
        for ($y = $x + 1; $y -lt $reps.Count; $y++) {
            $s = [ImgHash]::Score($reps[$x], $reps[$y])
            if ($s -lt $score) { $score = $s }
            if ($score -le 1) { break }
        }
    }
    if ($score -lt 1) { $score = 1 }
    $arr = $members.ToArray()
    [Array]::Sort($arr)
    $groups.Add(@{ Members = $arr; Score = $score })
}
$groupsByRoot = $null
$sorted = $groups.ToArray()
[Array]::Sort($sorted, [System.Comparison[object]]{ param($a, $b) $a.Members[0].CompareTo($b.Members[0]) })
[ImgHash]::Clear()

# ---------------- 6. KISAYOLLAR ----------------
# Klasor adlari Turkce karakterli; script ASCII kalsin diye karakter kodlariyla kuruluyor.
$s_ = [string][char]0x015F   # s (sedilli)
$i_ = [string][char]0x0131   # noktasiz i
$FullName = 'Tam E' + $s_ + 'le' + $s_ + 'meler'          # 3/3
$HalfName = 'Yar' + $i_ + 'm E' + $s_ + 'le' + $s_ + 'meler'   # 1/3 ve 2/3

$counts = @{ 3 = 0; 2 = 0; 1 = 0 }
$lnkOk = 0
$lnkErrors = New-Object 'System.Collections.Generic.List[string]'
$outRoot = $null

if ($sorted.Length -gt 0) {
    $outRoot = Join-Path $Root $OutName
    $suffix = 2
    while (Test-Path -LiteralPath $outRoot) { $outRoot = Join-Path $Root ("{0} ({1})" -f $OutName, $suffix); $suffix++ }
    New-Item -ItemType Directory -Path $outRoot | Out-Null

    $gno = 0
    foreach ($g in $sorted) {
        $gno++
        $counts[$g.Score]++
        if ($g.Score -eq 3) { $subName = $FullName } else { $subName = $HalfName }
        $sub = Join-Path $outRoot $subName
        if (-not (Test-Path -LiteralPath $sub)) { New-Item -ItemType Directory -Path $sub | Out-Null }
        $kno = 0
        foreach ($i in $g.Members) {
            $kno++
            $lnkPath = Join-Path $sub ("{0}(kopya{1:D2}).lnk" -f $gno, $kno)
            try {
                [Lnk]::Create($lnkPath, $files[$i].FullName)
                $lnkOk++
            } catch {
                $msg = $_.Exception.Message
                if ($null -ne $_.Exception.InnerException) { $msg = $_.Exception.InnerException.Message }
                $lnkErrors.Add(("{0}  [{1}]" -f $files[$i].FullName, $msg))
            }
        }
    }
}

# ---------------- 7. RAPOR ----------------
$sw.Stop()
Write-Host ''
Write-Host '=== SONUC ==='
Write-Host ("Taranan resim        : {0}" -f $N)
Write-Host ("Byte-ayni kume       : {0}" -f $identicalSets)
Write-Host ("Atlanan dosya        : {0}" -f ($skipped.Count + $shaErrors.Count))
Write-Host ("Tam eslesme grubu    : {0}" -f $counts[3])
Write-Host ("Yarim eslesme grubu  : {0}" -f ($counts[2] + $counts[1]))
Write-Host ("Olusturulan kisayol  : {0}" -f $lnkOk)
if ($null -ne $outRoot) { Write-Host ("Cikti klasoru        : {0}" -f $outRoot) } else { Write-Host 'Cikti klasoru        : (eslesme yok, olusturulmadi)' }
Write-Host ("Sure                 : {0:0.0} sn" -f $sw.Elapsed.TotalSeconds)

if ($webpCodecMissing -gt 0) {
    Write-Host ''
    Write-Host ("UYARI: {0} webp dosyasi acilamadi. Microsoft Store'dan 'WebP Image Extensions' kurun." -f $webpCodecMissing)
}
if ($dirErrors.Count -gt 0) {
    Write-Host ''
    Write-Host ("Erisilemeyen klasorler ({0}):" -f $dirErrors.Count)
    foreach ($d in $dirErrors) { Write-Host ("  {0}" -f $d) }
}
if ($skipped.Count -gt 0 -or $shaErrors.Count -gt 0) {
    Write-Host ''
    Write-Host 'Atlanan dosyalar:'
    foreach ($i in $shaErrors) { Write-Host ("  {0}  [okunamadi]" -f $files[$i].FullName) }
    foreach ($s in $skipped)   { Write-Host ("  {0}  [{1}]" -f $files[$s[0]].FullName, $s[1]) }
}
if ($lnkErrors.Count -gt 0) {
    Write-Host ''
    Write-Host 'Kisayolu olusturulamayan dosyalar:'
    foreach ($p in $lnkErrors) { Write-Host ("  {0}" -f $p) }
    Write-Host 'Bu listeyi paylasirsaniz sorun incelenebilir.'
}

$files = $null; $rep = $null; $parent = $null; $ok = $null; $sorted = $null; $groups = $null
[GC]::Collect()
```
