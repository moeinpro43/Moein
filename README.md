vless://dbdb91ac-da29-4f04-3f24-01cab3e97c71@game.celvixo.ir:2087?path=%2F&encryption=none&host=cp.xelzano.ir&type=ws&security=none#%E2%8F%A9%EF%B8%8FBetForward%20Gaming%7C%F0%9F%93%8A5.00GB%7C%E2%8F%B31D
{
  "dns" : {
    "disableCache" : false,
    "disableFallback" : false,
    "disableFallbackIfMatch" : false,
    "hosts" : {
      "cloudflare-dns.com" : [
        "104.16.248.249",
        "104.16.249.249",
        "2606:4700::6810:f8f9",
        "2606:4700::6810:f9f9"
      ],
      "common.dot.dns.yandex.net" : [
        "77.88.8.8",
        "77.88.8.1",
        "2a02:6b8::feed:0ff",
        "2a02:6b8:0:1::feed:0ff"
      ],
      "dns.alidns.com" : [
        "223.5.5.5",
        "223.6.6.6",
        "2400:3200::1",
        "2400:3200:baba::1"
      ],
      "dns.cloudflare.com" : [
        "104.16.132.229",
        "104.16.133.229",
        "2606:4700::6810:84e5",
        "2606:4700::6810:85e5"
      ],
      "dns.google" : [
        "8.8.8.8",
        "8.8.4.4",
        "2001:4860:4860::8888",
        "2001:4860:4860::8844"
      ],
      "dns.quad9.net" : [
        "9.9.9.9",
        "149.112.112.112",
        "2620:fe::fe",
        "2620:fe::9"
      ],
      "domain:googleapis.cn" : "googleapis.com",
      "dot.pub" : [
        "1.12.12.12",
        "120.53.53.53"
      ],
      "game.celvixo.ir" : "107.181.155.115",
      "one.one.one.one" : [
        "1.1.1.1",
        "1.0.0.1",
        "2606:4700:4700::1111",
        "2606:4700:4700::1001"
      ]
    },
    "queryStrategy" : "UseIP",
    "servers" : [
      "1.1.1.1"
    ],
    "tag" : "CAF20149-E43F-4697-BC47-2CE11C9E59C4"
  },
  "inbounds" : [
    {
      "listen" : "127.0.0.1",
      "port" : 59897,
      "protocol" : "socks",
      "settings" : {
        "auth" : "noauth",
        "udp" : true,
        "userLevel" : 8
      },
      "sniffing" : {
        "destOverride" : [
          "tls",
          "http",
          "quic"
        ],
        "domainsExcluded" : [
          "courier.push.apple.com"
        ],
        "enabled" : true,
        "metadataOnly" : false,
        "routeOnly" : true
      },
      "tag" : "socks"
    },
    {
      "listen" : "127.0.0.1",
      "port" : 59898,
      "protocol" : "socks",
      "settings" : {
        "auth" : "noauth",
        "udp" : true,
        "userLevel" : 8
      },
      "tag" : "directSocks"
    }
  ],
  "log" : {
    "access" : "/private/var/mobile/Containers/Shared/AppGroup/368A5579-4646-453E-8DFF-9386348E495E/access.log",
    "dnsLog" : false,
    "error" : "/private/var/mobile/Containers/Shared/AppGroup/368A5579-4646-453E-8DFF-9386348E495E/error.log",
    "loglevel" : "none"
  },
  "outbounds" : [
    {
      "mux" : {
        "concurrency" : -1,
        "enabled" : false
      },
      "protocol" : "VLESS",
      "settings" : {
        "vnext" : [
          {
            "address" : "game.celvixo.ir",
            "port" : 2087,
            "users" : [
              {
                "encryption" : "none",
                "id" : "dbdb91ac-da29-4f04-3f24-01cab3e97c71",
                "level" : 8
              }
            ]
          }
        ]
      },
      "streamSettings" : {
        "network" : "ws",
        "sockopt" : {
          "domainStrategy" : "UseIP",
          "happyEyeballs" : {
            "interleave" : 2,
            "maxConcurrentTry" : 4,
            "prioritizeIPv6" : false,
            "tryDelayMs" : 250
          }
        },
        "wsSettings" : {
          "host" : "cp.xelzano.ir",
          "path" : "/"
        }
      },
      "tag" : "proxy"
    },
    {
      "protocol" : "freedom",
      "streamSettings" : {
        "network" : "tcp",
        "sockopt" : {
          "domainStrategy" : "UseIP"
        }
      },
      "tag" : "direct"
    },
    {
      "protocol" : "blackhole",
      "settings" : {
        "response" : {
          "type" : "none"
        }
      },
      "tag" : "block"
    }
  ],
  "policy" : {
    "levels" : {
      "8" : {
        "bufferSize" : 0,
        "connIdle" : 30,
        "downlinkOnly" : 1,
        "handshake" : 4,
        "statsUserDownlink" : false,
        "statsUserUplink" : false,
        "uplinkOnly" : 1
      }
    },
    "system" : {
      "statsOutboundDownlink" : true,
      "statsOutboundUplink" : true
    }
  },
  "remarks" : "⏩️BetForward Gaming|📊5.00GB|⏳1D",
  "routing" : {
    "balancers" : [

    ],
    "domainStrategy" : "AsIs",
    "rules" : [
      {
        "ip" : "1.1.1.1",
        "outboundTag" : "proxy",
        "port" : "53",
        "ruleTag" : "rule-0",
        "type" : "field"
      },
      {
        "ip" : "8.8.8.8",
        "outboundTag" : "direct",
        "port" : "53",
        "ruleTag" : "rule-1",
        "type" : "field"
      },
      {
        "inboundTag" : "directSocks",
        "outboundTag" : "direct",
        "ruleTag" : "rule-2",
        "type" : "field"
      },
      {
        "network" : "udp",
        "outboundTag" : "block",
        "port" : "443",
        "ruleTag" : "rule-3"
      },
      {
        "ip" : "geoip:private",
        "outboundTag" : "direct",
        "ruleTag" : "rule-4"
      },
      {
        "domain" : "geosite:private",
        "outboundTag" : "direct",
        "ruleTag" : "rule-5"
      },
      {
        "domain" : [
          "domain:ir",
          "geosite:category-ir"
        ],
        "outboundTag" : "direct",
        "ruleTag" : "rule-6"
      },
      {
        "ip" : "geoip:ir",
        "outboundTag" : "direct",
        "ruleTag" : "rule-7"
      }
    ]
  },
  "stats" : {

  }
}
