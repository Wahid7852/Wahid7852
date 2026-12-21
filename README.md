# Hey, I'm Wahid 👋
![Profile Views](https://komarev.com/ghpvc/?username=Wahid7852&style=flat-square&color=blue)

```c
#include <stdio.h>

typedef struct {
    const char *name;
    const char *edu;
    const char *kernel;
    const char *thm;
    const char *skills[6];
    const char *motto;
} Engineer;

int main(void) {
    Engineer me = {
        .name   = "Abdul Wahid Khan (0xAnon)",
        .edu    = "M.Sc. Cyber Security, NFSU (2027)",
        .kernel = "7 patches in mainline Linux · Nova-Kernels · MT6785",
        .thm    = "TryHackMe Top 1% Globally",
        .skills = { "penetration testing", "DFIR",
                    "malware analysis", "binary exploitation",
                    "kernel development", "CTF" },
        .motto  = "I break systems to understand them. Then I harden them.",
    };

    printf("name   : %s\n", me.name);
    printf("edu    : %s\n", me.edu);
    printf("kernel : %s\n", me.kernel);
    printf("thm    : %s\n", me.thm);
    printf("skills : ");
    for (int i = 0; i < 6; i++)
        printf("%s%s", me.skills[i], i < 5 ? ", " : "\n");
    printf("motto  : \"%s\"\n", me.motto);

    return 0;
}
```

M.Sc. Cyber Security student at [NFSU](https://www.nfsu.ac.in/), working in penetration testing, digital forensics and incident response. Spent summer 2026 as a research intern at NIT Tiruchirappalli, measuring how well AI agents handle offensive security work. Paper in progress.

### Upstream
- **Linux kernel**, 7 patches in mainline: [intel-ish-hid](https://git.kernel.org/linus/f3f3f6df0522), [cfg80211](https://git.kernel.org/linus/3ea152f3f77e), [ksmbd](https://git.kernel.org/linus/2fd145f8865b), and four in ntfs ([1](https://git.kernel.org/linus/bada7bbb11aa), [2](https://git.kernel.org/linus/0ea30dd6eeab), [3](https://git.kernel.org/linus/5e7143476219), [4](https://git.kernel.org/linus/ea04295b4f1f))
- **Falco** (CNCF): `falco --list` no longer labels generic event fields as syscall-only ([libs#3050](https://github.com/falcosecurity/libs/pull/3050), [falco#3936](https://github.com/falcosecurity/falco/pull/3936))

### Projects
- [**packerlab**](https://github.com/Wahid7852/packerlab) - five Windows PE packers I wrote in C, used to grade unpackers and explain why each one failed ([site](https://packerlab.vercel.app))
- [**Trawld**](https://github.com/Wahid7852/trawld) - npm and PyPI vulnerability monitoring across developer machines, backed by OSV ([live](https://trawld.vercel.app))
- [**Rakshak**](https://github.com/Wahid7852/rakshak) - malware and intrusion detection, top 65 of 6,600 at the Indian Army Terrier Cyber Quest 2025. I built the insider-threat module
- [**UnTor**](https://github.com/Wahid7852/untor-tor) - flags Tor flows in a PCAP and ranks candidate relays, first runner-up at the Tamil Nadu Police Hackathon 2025
- [**CIVIC Sentinel**](https://github.com/Wahid7852/civic-sentinel) - anomaly detection on anonymised Aadhaar datasets with Isolation Forest, Z-score and LOF

### Off the clock
- [**Nova-Kernels**](https://github.com/Nova-Kernels/kernel_xiaomi_mt6785) - Linux 4.14 for the Redmi Note 8 Pro (MT6785): Binder backports, HMP to EAS scheduler migration, LZ4 zram
- Porting YAAP (Android 16) to the Motorola Edge 50 Neo, in progress
- [**YAWF**](https://github.com/Wahid7852/YAWF) - unofficial WhatsApp desktop client for Linux

### Elsewhere
- Spoke at IndiaFOSS 2026 on porting Android 16 to a device whose security stack doesn't exist yet ([video](https://www.youtube.com/watch?v=te8gj_1vIDY&t=7241s))
- Best Paper at ICAIDS 2026, for ConvLSTM intrusion detection on drone networks
- Winner, Delhi Police National Hackathon 2024
- CTFs on [TryHackMe](https://tryhackme.com/p/Wahid2584) and [CTFtime](https://ctftime.org/user/242092), with [writeups](https://wahid7852.cv/writeups) for the good ones

More on my [site](https://wahid7852.cv), including the [blog](https://wahid7852.cv/blog). Also on [LinkedIn](https://in.linkedin.com/in/wahidkhan7852).

[![Streak](https://streak-stats.demolab.com?user=Wahid7852&theme=blue-green&area=true&hide_border=true)](https://github.com/Wahid7852)
