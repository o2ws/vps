#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
================================================================================
           IPTV REBROADCAST PANEL - ALL-IN-ONE PRODUCTION SYSTEM
================================================================================
A complete, self-contained, high-performance IPTV Rebroadcast Panel in a single file.
Features:
- Self-bootstrapping: Auto-checks Python version, auto-installs FFmpeg on Ubuntu,
  and auto-installs all required Python packages.
- VPS Public IP Auto-Detection: Automatically detects the server's public IP.
- Standalone Universal Server: Automatically binds to your server's IP and domain.
- SQLite embedded database with automated schema migration.
- Robust FFmpeg stream supervisor with auto-reconnect, watchdog and process monitoring.
- HLS M3U8 streaming engine with source URL masking & directory traversal protection.
- Transcoding modes: Passthrough (Copy), 1080p, 720p, 480p, 360p, and Multi-Quality (ABR).
- Dynamic M3U playlist generation for IPTV clients (TiviMate, VLC, Smart IPTV).
- Multi-user authentication & token-based stream access control.
- System metrics (CPU, RAM, Disk, Network) with pure-Python fallback.
- Modern responsive dashboard (Desktop & Mobile) with Arabic & English interface.
- Built-in HLS video player preview.
- One-click Systemd service installer for 24/7 background operation on Ubuntu VPS.
================================================================================
"""

import sys
import os
import shutil
import subprocess
import platform
import re
import urllib.request
import urllib.parse
import json
import glob
import ssl

# ==============================================================================
# CONFIGURATION CONSTANTS (DEFAULT PORT & SERVER SETTINGS)
# ==============================================================================

# NOTE: Server Port & Host are configured at the very end of this file (SERVER_PORT = 8080)

# Automatic Custom Domain:
CUSTOM_DOMAIN = os.environ.get("CUSTOM_DOMAIN", "https://aboud1.cc.cd").strip().rstrip("/")

# Automatic Cloudflare Tunnel token:
CLOUDFLARE_TUNNEL_TOKEN = os.environ.get(
    "CLOUDFLARE_TUNNEL_TOKEN",
    "eyJhIjoiODQ3MjExZmI0MTgxNThhYzMyZTE5YTczMjM5N2RmNjgiLCJ0IjoiNTJmMDljYTgtNDFiOC00MzhhLTk5OGYtYTU1NjMwYTAzYmE0IiwicyI6Ik9URTVOREUwTUdNdFpETmpaQzAwT0dRNExUZ3dNR0V0TWpFNE5UUTVaR1l3WVdJNCJ9"
)

# ==============================================================================
# 1. BOOTSTRAP: PYTHON VERSION & DEPENDENCY AUTO-INSTALLATION
# ==============================================================================

MIN_PYTHON = (3, 8)
if sys.version_info < MIN_PYTHON:
    print(f"\n[FATAL ERROR] Python {MIN_PYTHON[0]}.{MIN_PYTHON[1]} or higher is required.")
    print(f"Current version: {sys.version.split()[0]}")
    print("Please upgrade Python to run IPTV Rebroadcast Panel.\n")
    sys.exit(1)


def check_and_install_ffmpeg():
    """Detect FFmpeg or auto-install on Ubuntu/Debian."""
    ffmpeg_bin = shutil.which("ffmpeg")
    if ffmpeg_bin:
        return ffmpeg_bin

    print("[*] FFmpeg was not detected in PATH. Checking operating system...")
    is_linux = platform.system().lower() == "linux"
    
    is_debian = False
    if is_linux and os.path.exists("/etc/os-release"):
        try:
            with open("/etc/os-release", "r") as f:
                content = f.read().lower()
                if "ubuntu" in content or "debian" in content:
                    is_debian = True
        except Exception:
            pass

    if is_debian:
        print("[!] Attempting automatic FFmpeg installation via apt-get...")
        try:
            cmd = ["apt-get", "update"]
            if hasattr(os, "geteuid") and os.geteuid() != 0:
                cmd = ["sudo", "apt-get", "update"]
            subprocess.check_call(cmd)

            cmd_install = ["apt-get", "install", "-y", "ffmpeg"]
            if hasattr(os, "geteuid") and os.geteuid() != 0:
                cmd_install = ["sudo", "apt-get", "install", "-y", "ffmpeg"]
            subprocess.check_call(cmd_install)
            print("[+] FFmpeg installed successfully!")
        except Exception as e:
            print(f"[!] Automatic installation failed: {e}")
            print("[!] Please install FFmpeg manually with: sudo apt-get update && sudo apt-get install -y ffmpeg")
    else:
        print("[!] Please ensure FFmpeg is installed and accessible in system PATH.")

    ffmpeg_bin = shutil.which("ffmpeg")
    return ffmpeg_bin or "ffmpeg"


def check_and_install_packages():
    """Verify and auto-install all required Python libraries via pip or apt."""
    required = {
        "uvicorn": "uvicorn",
        "starlette": "starlette",
        "jinja2": "jinja2",
        "python-multipart": "multipart",
        "requests": "requests",
        "httpx": "httpx",
    }
    
    optional = ["psutil"]

    to_install = []
    for pkg_name, import_name in required.items():
        try:
            __import__(import_name)
        except ImportError:
            to_install.append(pkg_name)

    if to_install:
        print(f"[*] Installing required packages: {', '.join(to_install)}...")
        
        # Build pip flags with --ignore-installed to prevent Debian package RECORD uninstallation errors
        pip_base = [sys.executable, "-m", "pip", "install", "--prefer-binary", "--ignore-installed"]
        try:
            help_out = subprocess.run([sys.executable, "-m", "pip", "install", "-h"], stdout=subprocess.PIPE, stderr=subprocess.DEVNULL, text=True, timeout=5).stdout
            if "--break-system-packages" in help_out:
                pip_base.append("--break-system-packages")
        except Exception:
            pass

        installed = False
        try:
            subprocess.check_call(pip_base + to_install)
            print("[+] Required packages installed successfully via pip.")
            installed = True
        except Exception as e:
            print(f"[!] Pip install batch failed ({e}). Attempting package-by-package / apt fallback...")

        if not installed:
            for pkg in to_install:
                try:
                    subprocess.check_call(pip_base + [pkg])
                except Exception:
                    try:
                        subprocess.check_call(pip_base + ["--no-deps", pkg])
                    except Exception:
                        pass

        # If any packages are STILL missing and apt-get is available (Debian / Ubuntu VPS)
        still_missing = []
        for pkg_name, import_name in required.items():
            try:
                __import__(import_name)
            except ImportError:
                still_missing.append(pkg_name)

        if still_missing and shutil.which("apt-get"):
            print(f"[*] Fallback: Installing missing packages via apt-get: {', '.join(still_missing)}...")
            apt_map = {
                "uvicorn": "python3-uvicorn",
                "starlette": "python3-starlette",
                "jinja2": "python3-jinja2",
                "python-multipart": "python3-multipart",
                "requests": "python3-requests",
            }
            apt_pkgs = [apt_map[p] for p in still_missing if p in apt_map]
            if apt_pkgs:
                try:
                    subprocess.run(["apt-get", "update", "-y"], stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL, timeout=60)
                    subprocess.check_call(["apt-get", "install", "-y"] + apt_pkgs)
                    print("[+] Missing packages installed via apt-get.")
                except Exception as e:
                    print(f"[!] Apt-get fallback failed: {e}")

    for opt in optional:
        try:
            __import__(opt)
        except ImportError:
            try:
                pip_cmd = [sys.executable, "-m", "pip", "install", "--prefer-binary", "--ignore-installed", opt]
                try:
                    help_out = subprocess.run([sys.executable, "-m", "pip", "install", "-h"], stdout=subprocess.PIPE, stderr=subprocess.DEVNULL, text=True, timeout=5).stdout
                    if "--break-system-packages" in help_out:
                        pip_cmd.append("--break-system-packages")
                except Exception:
                    pass
                subprocess.run(pip_cmd, stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL, timeout=20)
            except Exception:
                pass


FFMPEG_PATH = check_and_install_ffmpeg()

def _resolve_ffprobe_path() -> str:
    if FFMPEG_PATH and os.path.isabs(FFMPEG_PATH):
        cand = os.path.join(os.path.dirname(FFMPEG_PATH), "ffprobe" + (".exe" if FFMPEG_PATH.endswith(".exe") else ""))
        if os.path.isfile(cand):
            return cand
    return shutil.which("ffprobe") or "ffprobe"

FFPROBE_PATH = _resolve_ffprobe_path()

def check_ffmpeg_feature(flag: str) -> bool:
    try:
        res = subprocess.run([FFMPEG_PATH, "-h", "full"], stdout=subprocess.PIPE, stderr=subprocess.DEVNULL, text=True, timeout=5)
        return flag in res.stdout
    except Exception:
        return False

def check_drawtext_shaping_support() -> bool:
    try:
        res = subprocess.run([FFMPEG_PATH, "-h", "filter=drawtext"], stdout=subprocess.PIPE, stderr=subprocess.DEVNULL, text=True, timeout=5)
        return "text_shaping" in res.stdout
    except Exception:
        return False

FFMPEG_HAS_EXTENSION_PICKY = check_ffmpeg_feature("extension_picky")
FFMPEG_HAS_CENC_KEYS = check_ffmpeg_feature("cenc_decryption_keys")
FFMPEG_HAS_CENC_KEY = check_ffmpeg_feature("cenc_decryption_key")
FFMPEG_HAS_DRAWTEXT_SHAPING = check_drawtext_shaping_support()

check_and_install_packages()

# ==============================================================================
# 2. CORE IMPORTS & FRAMEWORK SETUP
# ==============================================================================

import time
import asyncio
import signal
import sqlite3
import hashlib
import hmac
import secrets
import threading
from datetime import datetime, timezone, timedelta
from typing import Dict, List, Optional, Any

from starlette.applications import Starlette
from starlette.requests import Request
from starlette.responses import (
    Response,
    JSONResponse,
    HTMLResponse,
    RedirectResponse,
    FileResponse,
    StreamingResponse,
)
import httpx
from starlette.routing import Route, WebSocketRoute
from starlette.websockets import WebSocket, WebSocketDisconnect
from starlette.middleware import Middleware
from starlette.middleware.cors import CORSMiddleware
import uvicorn

try:
    import psutil
    HAS_PSUTIL = True
except ImportError:
    HAS_PSUTIL = False

# ==============================================================================
# 3. DIRECTORIES & SYSTEM CONFIGURATION
# ==============================================================================

BASE_DIR = os.path.dirname(os.path.abspath(__file__))
DATA_DIR = os.path.join(BASE_DIR, "data")
STREAMS_DIR = os.path.join(BASE_DIR, "streams")
LOGS_DIR = os.path.join(DATA_DIR, "logs")
LOGOS_DIR = os.path.join(DATA_DIR, "logos")
DB_PATH = os.path.join(DATA_DIR, "panel.db")
JSON_DB_PATH = os.path.join(DATA_DIR, "panel.json")

os.makedirs(DATA_DIR, exist_ok=True)
os.makedirs(STREAMS_DIR, exist_ok=True)
os.makedirs(LOGS_DIR, exist_ok=True)
os.makedirs(LOGOS_DIR, exist_ok=True)

# Quality Profiles Definition (14 Resolutions + Passthrough + Multi-ABR)
QUALITY_PROFILES = {
    "copy": {"name": "Passthrough (Direct Copy)", "desc": "Zero CPU re-encoding", "scale": None},
    "original": {"name": "Original Quality (Same Resolution H.264)", "desc": "Preserve source resolution & high bitrate"},
    "smart": {"name": "Smart Universal (720p H.264)", "width": 1280, "height": 720, "v_bitrate": "2200k", "maxrate": "2500k", "bufsize": "4500k", "desc": "Universal compatibility"},
    "144p": {"name": "144p (256x144) Ultra Low", "width": 256, "height": 144, "v_bitrate": "200k", "maxrate": "250k", "bufsize": "400k"},
    "160p": {"name": "160p (284x160) Very Low", "width": 284, "height": 160, "v_bitrate": "250k", "maxrate": "300k", "bufsize": "500k"},
    "240p": {"name": "240p (426x240) Low", "width": 426, "height": 240, "v_bitrate": "400k", "maxrate": "500k", "bufsize": "800k"},
    "320p": {"name": "320p (568x320) Mobile Low", "width": 568, "height": 320, "v_bitrate": "500k", "maxrate": "600k", "bufsize": "1000k"},
    "360p": {"name": "360p (640x360) Mobile SD", "width": 640, "height": 360, "v_bitrate": "650k", "maxrate": "800k", "bufsize": "1300k"},
    "480p": {"name": "480p (854x480) Standard SD", "width": 854, "height": 480, "v_bitrate": "1200k", "maxrate": "1400k", "bufsize": "2400k"},
    "576p": {"name": "576p (1024x576) PAL Widescreen", "width": 1024, "height": 576, "v_bitrate": "1600k", "maxrate": "1800k", "bufsize": "3200k"},
    "616p": {"name": "616p (1096x616) Enhanced SD", "width": 1096, "height": 616, "v_bitrate": "1900k", "maxrate": "2200k", "bufsize": "3800k"},
    "720p": {"name": "720p (1280x720) HD", "width": 1280, "height": 720, "v_bitrate": "2500k", "maxrate": "2800k", "bufsize": "5000k"},
    "868p": {"name": "868p (1544x868) High Plus", "width": 1544, "height": 868, "v_bitrate": "3200k", "maxrate": "3600k", "bufsize": "6400k"},
    "900p": {"name": "900p (1600x900) HD+", "width": 1600, "height": 900, "v_bitrate": "3800k", "maxrate": "4200k", "bufsize": "7600k"},
    "1080p": {"name": "1080p (1920x1080) Full HD", "width": 1920, "height": 1080, "v_bitrate": "4500k", "maxrate": "5000k", "bufsize": "9000k"},
    "1920p": {"name": "1920p (1920x1080) Full HD", "width": 1920, "height": 1080, "v_bitrate": "4500k", "maxrate": "5000k", "bufsize": "9000k"},
    "2160p": {"name": "2160p (3840x2160) 4K Ultra HD", "width": 3840, "height": 2160, "v_bitrate": "10000k", "maxrate": "12000k", "bufsize": "20000k"},
    "multi": {"name": "Multi-Quality ABR (720p + 480p + 360p)", "desc": "Adaptive Bitrate master playlist"}
}

# Supported Audio Encoders / Codecs (ترميزات الصوت المدعومة)
AUDIO_CODECS = {
    "aac": {"name": "AAC (الموصى به - Universal Stereo)", "codec": "aac", "bitrate": "128k", "rate": "44100"},
    "mp2": {"name": "MP2 / MP2A (MPEG-2 Audio لأجهزة الاستقبال)", "codec": "mp2", "bitrate": "192k", "rate": "48000"},
    "mp3": {"name": "MP3 (MPEG Audio Layer 3)", "codec": "libmp3lame", "bitrate": "128k", "rate": "44100"},
    "ac3": {"name": "AC3 (Dolby Digital Audio)", "codec": "ac3", "bitrate": "192k", "rate": "48000"},
    "opus": {"name": "Opus (Low Latency / High Fidelity)", "codec": "libopus", "bitrate": "96k", "rate": "48000"},
    "copy": {"name": "Direct Copy (نسخ الصوت الأصلي كما هو)", "codec": "copy", "bitrate": None, "rate": None}
}

# Voice Modulation Effects (تأثيرات وتعديل صوت البث)
VOICE_EFFECTS = {
    "none": {"name": "عادي (الصوت الأصلي بدون تعديل)", "filter": None},
    "robot": {"name": "روبوت (Robot Metallic Voice)", "filter": "flanger=delay=5:depth=2:regen=50:width=80:speed=0.5,asetrate=44100*0.9,atempo=1.11"},
    "woman": {"name": "صوت امرأة (Woman / High Pitch)", "filter": "asetrate=44100*1.22,atempo=1/1.22"},
    "man": {"name": "صوت رجل عميق (Man / Deep Pitch)", "filter": "asetrate=44100*0.82,atempo=1/0.82"},
    "child": {"name": "صوت طفل (Child / High Pitch)", "filter": "asetrate=44100*1.42,atempo=1/1.42"},
    "chipmunk": {"name": "صوت سنجاب (Chipmunk / Ultra High Fast)", "filter": "asetrate=44100*1.65,atempo=1/1.65"},
    "astronaut": {"name": "رائد فضاء / لاسلكي (Astronaut Radio Comms)", "filter": "highpass=f=400,lowpass=f=2800,volume=1.4,chorus=0.7:0.9:55:0.4:0.25:2"},
    "echo": {"name": "مكرر صوت وصدى (Echo / Reverb Effect)", "filter": "aecho=0.8:0.88:400:0.3"},
    "megaphone": {"name": "مكبر صوت / إذاعة ملعب (Megaphone / Bullhorn)", "filter": "highpass=f=600,lowpass=f=2200,volume=2.0,acrusher=bits=8:mode=log"},
    "deep_bass": {"name": "صوت ثخين وضخم (Bass Boosted Heavy Deep)", "filter": "bass=g=12:f=100:w=0.6,equalizer=f=120:width_type=h:width=60:g=8"},
    "radio_news": {"name": "معلق رياضي / استوديو (Broadcast Studio Clarity)", "filter": "compand=attacks=0.05:decays=0.2:points=-80/-80|-30/-15|0/-3:soft-knee=6,treble=g=5:f=3000"}
}

# Video Color & Contrast Enhancements (تغميق وتجميل الألوان ليبدو مثل 4K)
COLOR_ENHANCEMENTS = {
    "none": {"name": "عادي (بدون تعديل ألوان)", "filter": None},
    "vibrant_4k": {"name": "ألوان سينمائية وتوضيح فائق كأنه 4K (Ultra 4K Sharpness & Vibrance)", "filter": "eq=saturation=1.3:contrast=1.12:brightness=0.01:gamma=0.98,unsharp=5:5:0.8:5:5:0.4"},
    "deep_contrast": {"name": "تغميق وتباين احترافي (Deep Cinema Contrast)", "filter": "eq=contrast=1.2:saturation=1.2:brightness=-0.02:gamma=0.92,unsharp=3:3:0.6:3:3:0.3"},
    "hdr_pop": {"name": "نمط ألوان HDR حيوية ومشرقة (HDR Dynamic Range Pop)", "filter": "eq=saturation=1.35:contrast=1.15:gamma=1.02,unsharp=7:7:1.0:7:7:0.5"},
    "sports_boost": {"name": "نمط مباريات ورياضة فائق الحدة والوضوح (Sports Crisp Sharpness)", "filter": "unsharp=7:7:1.2:5:5:0.6,eq=saturation=1.25:contrast=1.08"}
}

# ==============================================================================
# 4. VPS PUBLIC IP EXTRACTION & CLOUDFLARE TUNNEL AUTO-INSTALL
# ==============================================================================

def get_vps_public_ip() -> str:
    """Extract VPS external public IP using multiple reliable external resolvers."""
    services = [
        "https://api.ipify.org",
        "https://ifconfig.me/ip",
        "https://icanhazip.com",
        "https://ipecho.net/plain"
    ]
    for s in services:
        try:
            req = urllib.request.Request(s, headers={"User-Agent": "curl/7.68.0"})
            with urllib.request.urlopen(req, timeout=4) as resp:
                ip = resp.read().decode("utf-8").strip()
                if ip and re.match(r"^\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}$", ip):
                    parts = [int(p) for p in ip.split(".")]
                    if all(0 <= p <= 255 for p in parts):
                        return ip
        except Exception:
            continue
    return "127.0.0.1"

VPS_PUBLIC_IP = get_vps_public_ip()

def check_and_install_cloudflared() -> Optional[str]:
    """Detect cloudflared binary or download standalone binary automatically."""
    cf_bin = shutil.which("cloudflared")
    if cf_bin:
        return cf_bin

    local_bin = os.path.join(DATA_DIR, "cloudflared")
    if os.path.exists(local_bin) and os.access(local_bin, os.X_OK):
        return local_bin

    print("[*] cloudflared not found in PATH. Downloading official binary for your system...")
    arch = platform.machine().lower()
    url = None
    if "x86_64" in arch or "amd64" in arch:
        url = "https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64"
    elif "aarch64" in arch or "arm64" in arch:
        url = "https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-arm64"
    elif "arm" in arch:
        url = "https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-arm"

    if url:
        try:
            urllib.request.urlretrieve(url, local_bin)
            os.chmod(local_bin, 0o755)
            print(f"[+] cloudflared downloaded and installed to {local_bin}")
            return local_bin
        except Exception as e:
            print(f"[!] Could not download cloudflared: {e}")

    return None

class CloudflareTunnelManager:
    """Manages the background cloudflared tunnel daemon."""
    _proc = None
    _stop = False
    _thread: Optional[threading.Thread] = None
    _lock = threading.Lock()
    _restart_count = 0
    _last_error = ""
    _started_at = 0.0

    @classmethod
    def get_status(cls) -> dict:
        token = JsonDB.get_setting("cloudflare_tunnel_token", "").strip() or CLOUDFLARE_TUNNEL_TOKEN.strip()
        proc = cls._proc
        running = bool(proc and proc.poll() is None)
        return {
            "configured": bool(token),
            "running": running,
            "pid": proc.pid if running else None,
            "restarts": cls._restart_count,
            "last_error": cls._last_error,
        }

    @classmethod
    def start(cls):
        token = JsonDB.get_setting("cloudflare_tunnel_token", "").strip() or CLOUDFLARE_TUNNEL_TOKEN.strip()
        if not token:
            cls._last_error = "No Cloudflare tunnel token configured"
            return

        cf_bin = check_and_install_cloudflared()
        if not cf_bin:
            cls._last_error = "cloudflared binary not available"
            print("[!] Cloudflare Tunnel binary not available. Skipping tunnel startup.")
            return

        with cls._lock:
            if cls._thread and cls._thread.is_alive() and cls._proc and cls._proc.poll() is None:
                return
            cls._stop = False

            def _runner():
                while not cls._stop:
                    active_tok = JsonDB.get_setting("cloudflare_tunnel_token", "").strip() or CLOUDFLARE_TUNNEL_TOKEN.strip()
                    if not active_tok:
                        cls._last_error = "No tunnel token configured"
                        break
                    try:
                        cmd = [cf_bin, "tunnel", "--loglevel", "info", "run", "--token", active_tok]
                        cf_log = os.path.join(LOGS_DIR, "cloudflared.log")
                        out = open(cf_log, "a", encoding="utf-8")
                        try:
                            cls._proc = subprocess.Popen(
                                cmd,
                                stdout=out,
                                stderr=subprocess.STDOUT,
                                stdin=subprocess.DEVNULL
                            )
                            cls._started_at = time.time()
                            cls._last_error = ""
                        finally:
                            out.close()
                        rc = cls._proc.wait()
                        if not cls._stop:
                            cls._restart_count += 1
                            cls._last_error = f"Exited with code {rc}"
                            try:
                                AlertManager.send_alert("cloudflare_down", f"انقطع نفق Cloudflare Tunnel (exit {rc}) - جاري إعادة التشغيل...")
                            except Exception:
                                pass
                    except Exception as e:
                        cls._restart_count += 1
                        cls._last_error = str(e)[:200]
                        time.sleep(5)
                    if not cls._stop:
                        time.sleep(3)

            cls._thread = threading.Thread(target=_runner, daemon=True)
            cls._thread.start()
            print("[+] Cloudflare Tunnel worker started in background.")

    @classmethod
    def stop(cls):
        cls._stop = True
        proc = cls._proc
        if proc:
            try:
                proc.terminate()
                proc.wait(timeout=3)
            except Exception:
                try:
                    proc.kill()
                    proc.wait(timeout=2)
                except Exception:
                    pass
        cls._proc = None
        t = cls._thread
        if t and t.is_alive() and t is not threading.current_thread():
            t.join(timeout=4)
        cls._thread = None

    @classmethod
    def restart(cls) -> dict:
        cls.stop()
        time.sleep(0.3)
        cls.start()
        return cls.get_status()

# ==============================================================================
# 5. DATABASE INITIALIZATION & OPERATIONS
# ==============================================================================

def hash_password(password: str, salt: Optional[str] = None) -> tuple:
    if not salt:
        salt = secrets.token_hex(16)
    hashed = hashlib.pbkdf2_hmac(
        "sha256", password.encode("utf-8"), salt.encode("utf-8"), 100000
    ).hex()
    return hashed, salt

def verify_password(password: str, stored_hash: str, salt: str) -> bool:
    if not stored_hash or not salt:
        return False
    calc_hash, _ = hash_password(password, salt)
    return hmac.compare_digest(calc_hash, stored_hash)

class JsonDB:
    """
    High-Performance, Thread-Safe JSON Database Engine.
    Stores all panel state (channels, users, settings, logs) in data/panel.json.
    Includes atomic writes, auto-reloading if edited externally, and automatic
    migration from legacy SQLite panel.db.
    """
    _lock = threading.RLock()
    _last_mtime = 0.0
    _last_check_ts = 0.0
    _data = {
        "settings": {},
        "channels": [],
        "users": [],
        "stream_logs": []
    }

    @classmethod
    def _now(cls) -> str:
        return time.strftime("%Y-%m-%d %H:%M:%S")

    @classmethod
    def load(cls):
        with cls._lock:
            if os.path.exists(JSON_DB_PATH):
                try:
                    cls._last_mtime = os.path.getmtime(JSON_DB_PATH)
                    cls._last_check_ts = time.time()
                    with open(JSON_DB_PATH, "r", encoding="utf-8") as f:
                        loaded = json.load(f)
                    cls._data["settings"] = loaded.get("settings", {})
                    cls._data["channels"] = loaded.get("channels", [])
                    cls._data["users"] = loaded.get("users", [])
                    cls._data["stream_logs"] = loaded.get("stream_logs", [])
                    cls._data["scheduler_events"] = loaded.get("scheduler_events", [])
                    # Reset running streams to offline upon startup
                    for ch in cls._data["channels"]:
                        if ch.get("status") == "running":
                            ch["status"] = "offline"
                            ch["pid"] = None
                    if not cls._data["settings"].get("jwt_secret"):
                        cls._data["settings"]["jwt_secret"] = secrets.token_hex(32)
                    if not cls._data["settings"].get("custom_domain") and CUSTOM_DOMAIN:
                        cls._data["settings"]["custom_domain"] = CUSTOM_DOMAIN
                    cls._data["settings"]["vps_ip"] = VPS_PUBLIC_IP
                    p2p_defaults = {
                        "p2p_enabled": "1",
                        "p2p_priority_percent": "85",
                        "p2p_peer_timeout_ms": "3500",
                        "p2p_max_peers": "20",
                        "p2p_cache_mb": "100",
                        "p2p_cache_ttl_sec": "120",
                        "p2p_rollout_percent": "100",
                        "p2p_trackers": "",
                        "p2p_stun_servers": "stun:stun.l.google.com:19302,stun:stun1.l.google.com:19302",
                        "p2p_turn_url": "",
                        "p2p_turn_user": "",
                        "p2p_turn_pass": "",
                    }
                    for pk, pv in p2p_defaults.items():
                        cls._data["settings"].setdefault(pk, pv)
                    cls._ensure_default_channels()
                    cls.save()
                    return
                except Exception as e:
                    print(f"[!] Warning reading panel.json: {e}")

            # Check if legacy SQLite database exists to migrate
            if os.path.exists(DB_PATH):
                cls.migrate_from_sqlite()
                return

            cls._init_defaults()
            cls._ensure_default_channels()
            cls.save()

    @classmethod
    def _ensure_default_channels(cls):
        """Ensure pre-configured auto-start channels exist in panel.json."""
        defaults = [
            {
                "name": "MAX PIus 1",
                "slug": "max_plus_1",
                "source_url": "http://go8knm.optikl.ink/O/live/8/8/7256.m3u8",
                "rtmp_push_url": "rtmp://vsu.okcdn.ru/input/18219321335431_21519509752455_ywzu4tu5du",
                "logo_url": "https://up6.cc/2026/12/179759607930711.png",
                "logo_mode": "fullscreen",
                "transcode_mode": "copy",
                "audio_codec": "aac",
                "auto_restart": 1,
                "auto_start": 1,
            },
            {
                "name": "MAX PIus 2",
                "slug": "max_plus_2",
                "source_url": "http://go8knm.optikl.ink/O/live/8/8/55414.m3u8",
                "rtmp_push_url": "rtmp://vsu.okcdn.ru/input/18130709061255_21360196061831_3hap2utpx4",
                "logo_url": "https://up6.cc/2026/12/17975960793922.png",
                "logo_mode": "fullscreen",
                "transcode_mode": "copy",
                "audio_codec": "aac",
                "auto_restart": 1,
                "auto_start": 1,
            },
        ]
        existing_slugs = {str(c.get("slug", "")).strip() for c in cls._data.get("channels", [])}
        next_id = max([c.get("id", 0) for c in cls._data.get("channels", [])], default=0) + 1
        for d in defaults:
            if d["slug"] not in existing_slugs:
                rec = cls._build_channel_record(next_id, d)
                rec["auto_start"] = 1
                cls._data["channels"].append(rec)
                existing_slugs.add(d["slug"])
                next_id += 1

    @classmethod
    def _init_defaults(cls):
        cls._data["settings"] = {
            "panel_name": "IPTV REBROADCAST PANEL",
            "server_port": "8080",
            "server_host": "0.0.0.0",
            "jwt_secret": secrets.token_hex(32),
            "hls_segment_duration": "4",
            "hls_list_size": "6",
            "default_language": "ar",
            "timezone_offset": "3",
            "custom_domain": CUSTOM_DOMAIN,
            "vps_ip": VPS_PUBLIC_IP,
            "require_stream_token": "0",
            "allowed_embed_domains": "",
            "telegram_bot_token": "",
            "telegram_chat_id": "",
            "alert_webhook_url": "",
            "xtream_proxy_enabled": "0",
            "xtream_upstream_host": os.environ.get("XTREAM_UPSTREAM_HOST", ""),
            "xtream_upstream_user": os.environ.get("XTREAM_UPSTREAM_USER", ""),
            "xtream_upstream_pass": os.environ.get("XTREAM_UPSTREAM_PASS", ""),
            "xtream_upstream_ua": "VLC/3.0.18 LibVLC/3.0.18",
            "xtream_client_user": "",
            "xtream_client_pass": "",
            "xtream_client_max_connections": "0",
            "xtream_client_exp_date": "",
            "xtream_shared_relay": "1",
            "xtream_buffer_kb": "1536",
            "p2p_enabled": "1",
            "p2p_priority_percent": "85",
            "p2p_peer_timeout_ms": "3500",
            "p2p_max_peers": "20",
            "p2p_cache_mb": "100",
            "p2p_cache_ttl_sec": "120",
            "p2p_rollout_percent": "100",
            "p2p_trackers": "",
            "p2p_stun_servers": "stun:stun.l.google.com:19302,stun:stun1.l.google.com:19302",
            "p2p_turn_url": "",
            "p2p_turn_user": "",
            "p2p_turn_pass": "",
        }
        admin_user = "admin"
        admin_pass = os.environ.get("ADMIN_PASSWORD", "").strip() or "admin123"
        h, s = hash_password(admin_pass)
        t = secrets.token_hex(20)
        cls._data["users"] = [{
            "id": 1,
            "username": admin_user,
            "password_hash": h,
            "salt": s,
            "role": "admin",
            "status": "active",
            "token": t,
            "exp_date": "",
            "max_connections": 0,
            "created_at": cls._now()
        }]
        cls._data["channels"] = []
        cls._data["stream_logs"] = []
        cls._data["scheduler_events"] = []

        print("\n" + "="*65)
        print(" [FIRST RUN SETUP] Default administrator account created in panel.json:")
        print(f"  Username: {admin_user}")
        print(f"  Password: {admin_pass}")
        print("  Please change this password from the dashboard after logging in.")
        print("="*65 + "\n")

    @classmethod
    def migrate_from_sqlite(cls):
        try:
            conn = sqlite3.connect(DB_PATH)
            conn.row_factory = sqlite3.Row
            cur = conn.cursor()

            cls._data["settings"] = {
                "panel_name": "IPTV REBROADCAST PANEL",
                "server_port": "8080",
                "server_host": "0.0.0.0",
                "jwt_secret": secrets.token_hex(32),
                "hls_segment_duration": "4",
                "hls_list_size": "6",
                "default_language": "ar",
                "timezone_offset": "3",
                "custom_domain": CUSTOM_DOMAIN,
                "vps_ip": VPS_PUBLIC_IP
            }
            try:
                for r in cur.execute("SELECT key, value FROM settings"):
                    cls._data["settings"][r["key"]] = r["value"]
            except Exception:
                pass
            if not cls._data["settings"].get("custom_domain") and CUSTOM_DOMAIN:
                cls._data["settings"]["custom_domain"] = CUSTOM_DOMAIN
            cls._data["settings"]["vps_ip"] = VPS_PUBLIC_IP

            cls._data["channels"] = []
            try:
                for r in cur.execute("SELECT * FROM channels"):
                    ch = dict(r)
                    ch["status"] = "offline"
                    ch["pid"] = None
                    cls._data["channels"].append(ch)
            except Exception:
                pass

            cls._data["users"] = []
            try:
                for r in cur.execute("SELECT * FROM users"):
                    cls._data["users"].append(dict(r))
            except Exception:
                pass

            cls._data["stream_logs"] = []
            try:
                for r in cur.execute("SELECT * FROM stream_logs ORDER BY id DESC LIMIT 500"):
                    cls._data["stream_logs"].append(dict(r))
            except Exception:
                pass

            conn.close()
            cls.save()
            print("[+] Successfully migrated all channels, users, and settings from SQLite panel.db to JSON panel.json!")
        except Exception as e:
            print(f"[!] Migration from SQLite to JSON failed: {e}")
            cls._init_defaults()
            cls._ensure_default_channels()
            cls.save()

    @classmethod
    def _ensure_default_channels(cls):
        """Ensure pre-configured auto-start channels exist in panel.json."""
        defaults = [
            {
                "name": "MAX PIus 1",
                "slug": "max_plus_1",
                "source_url": "http://go8knm.optikl.ink/O/live/8/8/7256.m3u8",
                "rtmp_push_url": "rtmp://vsu.okcdn.ru/input/18219321335431_21519509752455_ywzu4tu5du",
                "logo_url": "https://up6.cc/2026/12/179759607930711.png",
                "logo_mode": "fullscreen",
                "transcode_mode": "copy",
                "audio_codec": "aac",
                "auto_restart": 1,
                "auto_start": 1,
            },
            {
                "name": "MAX PIus 2",
                "slug": "max_plus_2",
                "source_url": "http://go8knm.optikl.ink/O/live/8/8/55414.m3u8",
                "rtmp_push_url": "rtmp://vsu.okcdn.ru/input/18130709061255_21360196061831_3hap2utpx4",
                "logo_url": "https://up6.cc/2026/12/17975960793922.png",
                "logo_mode": "fullscreen",
                "transcode_mode": "copy",
                "audio_codec": "aac",
                "auto_restart": 1,
                "auto_start": 1,
            },
        ]
        existing_slugs = {str(c.get("slug", "")).strip() for c in cls._data.get("channels", [])}
        next_id = max([c.get("id", 0) for c in cls._data.get("channels", [])], default=0) + 1
        for d in defaults:
            if d["slug"] not in existing_slugs:
                rec = cls._build_channel_record(next_id, d)
                rec["auto_start"] = 1
                cls._data["channels"].append(rec)
                existing_slugs.add(d["slug"])
                next_id += 1

    @classmethod
    def check_reload(cls):
        """Auto-reloads panel.json if edited externally on disk by user."""
        with cls._lock:
            now = time.time()
            if (now - cls._last_check_ts) < 0.5:
                return
            cls._last_check_ts = now
            if not os.path.exists(JSON_DB_PATH):
                return
            try:
                mtime = os.path.getmtime(JSON_DB_PATH)
                if mtime > cls._last_mtime:
                    with open(JSON_DB_PATH, "r", encoding="utf-8") as f:
                        loaded = json.load(f)
                    cls._last_mtime = mtime
                    cls._data["settings"] = loaded.get("settings", {})
                    cls._data["channels"] = loaded.get("channels", [])
                    cls._data["users"] = loaded.get("users", [])
                    cls._data["stream_logs"] = loaded.get("stream_logs", [])
                    cls._data["scheduler_events"] = loaded.get("scheduler_events", [])
            except Exception as e:
                print(f"[!] Error reloading panel.json: {e}")

    @classmethod
    def save(cls):
        with cls._lock:
            tmp = f"{JSON_DB_PATH}.{os.getpid()}.tmp"
            try:
                with open(tmp, "w", encoding="utf-8") as f:
                    json.dump(cls._data, f, ensure_ascii=False, indent=2)
                os.replace(tmp, JSON_DB_PATH)
                cls._last_mtime = os.path.getmtime(JSON_DB_PATH)
                cls._last_check_ts = time.time()
            except Exception as e:
                print(f"[!] Error saving panel.json: {e}")
                try:
                    if os.path.exists(tmp):
                        os.remove(tmp)
                except Exception:
                    pass

    # Settings
    @classmethod
    def get_setting(cls, key: str, default: str = "") -> str:
        cls.check_reload()
        with cls._lock:
            return str(cls._data["settings"].get(key, default))

    @classmethod
    def set_setting(cls, key: str, value: str):
        with cls._lock:
            cls._data["settings"][key] = str(value)
            cls.save()

    # Channels
    @classmethod
    def get_channels(cls) -> List[dict]:
        cls.check_reload()
        with cls._lock:
            return [dict(c) for c in cls._data["channels"]]

    @classmethod
    def get_channel(cls, channel_id: int) -> Optional[dict]:
        cls.check_reload()
        with cls._lock:
            for c in cls._data["channels"]:
                if c["id"] == channel_id:
                    return dict(c)
            return None

    @classmethod
    def get_channel_by_slug(cls, slug: str) -> Optional[dict]:
        cls.check_reload()
        with cls._lock:
            for c in cls._data["channels"]:
                if c["slug"] == slug:
                    return dict(c)
            return None

    @classmethod
    def get_running_channels(cls) -> List[dict]:
        cls.check_reload()
        with cls._lock:
            return [dict(c) for c in cls._data["channels"] if c.get("status") == "running"]

    @classmethod
    def _build_channel_record(cls, new_id: int, data: dict) -> dict:
        now = cls._now()
        def _opt_int(val):
            try:
                return int(val) if val not in (None, "", "null") else None
            except Exception:
                return None

        return {
            "id": new_id,
            "name": data.get("name", ""),
            "slug": data["slug"],
            "source_url": data.get("source_url", ""),
            "transcode_mode": data.get("transcode_mode", "copy"),
            "audio_codec": data.get("audio_codec", "aac"),
            "status": "offline",
            "pid": None,
            "auto_restart": int(data.get("auto_restart", 1)),
            "restart_count": 0,
            "last_error": "",
            "created_at": now,
            "updated_at": now,
            "logo_url": data.get("logo_url", ""),
            "logo_mode": data.get("logo_mode", "none"),
            "rtmp_push_url": data.get("rtmp_push_url", ""),
            "overlay_text": data.get("overlay_text", ""),
            "text_position": data.get("text_position", "top_right"),
            "text_color": data.get("text_color", "white"),
            "text_size": int(data.get("text_size", 26)),
            "multi_profiles": data.get("multi_profiles", ["720p", "480p", "360p"]),
            "text_shadow": int(data.get("text_shadow", 0)),
            "shadow_color": data.get("shadow_color", "black@0.8"),
            "shadow_x": int(data.get("shadow_x", 3)),
            "shadow_y": int(data.get("shadow_y", 3)),
            "enable_blur": int(data.get("enable_blur", 0)),
            "blur_x": int(data.get("blur_x", 0)),
            "blur_y": int(data.get("blur_y", 0)),
            "blur_w": int(data.get("blur_w", 120)),
            "blur_h": int(data.get("blur_h", 60)),
            "blur_power": int(data.get("blur_power", 10)),
            "enable_delogo": int(data.get("enable_delogo", 0)),
            "delogo_x": int(data.get("delogo_x", 0)),
            "delogo_y": int(data.get("delogo_y", 0)),
            "delogo_w": int(data.get("delogo_w", 120)),
            "delogo_h": int(data.get("delogo_h", 60)),
            "color_enhancement": data.get("color_enhancement", "none"),
            "voice_effect": data.get("voice_effect", "none"),
            "ticker_enabled": int(data.get("ticker_enabled", 0)),
            "ticker_text": data.get("ticker_text", ""),
            "ticker_speed": int(data.get("ticker_speed", 120)),
            "ticker_direction": data.get("ticker_direction", "rtl"),
            "ticker_position": data.get("ticker_position", "bottom"),
            "ticker_fontsize": int(data.get("ticker_fontsize", 24)),
            "ticker_fontcolor": data.get("ticker_fontcolor", "yellow"),
            "ticker_boxcolor": data.get("ticker_boxcolor", "black@0.75"),
            "ultra_buffer": int(data.get("ultra_buffer", 0)),
            "buffer_duration": int(data.get("buffer_duration", 30)),
            "drm_clearkey": str(data.get("drm_clearkey", "")).strip(),
            "http_user_agent": str(data.get("http_user_agent", "")).strip(),
            "http_referer": str(data.get("http_referer", "")).strip(),
            "http_origin": str(data.get("http_origin", "")).strip(),
            "http_cookie": str(data.get("http_cookie", "")).strip(),
            "custom_headers": data.get("custom_headers", []) if isinstance(data.get("custom_headers"), list) else [],
            "fallback_source_url": data.get("fallback_source_url", ""),
            "custom_width": _opt_int(data.get("custom_width")),
            "custom_height": _opt_int(data.get("custom_height")),
            "aspect_ratio_mode": str(data.get("aspect_ratio_mode", "pad")).strip(),
            "logo_x": _opt_int(data.get("logo_x")),
            "logo_y": _opt_int(data.get("logo_y")),
            "logo_w": _opt_int(data.get("logo_w")),
            "logo_h": _opt_int(data.get("logo_h")),
            "category": str(data.get("category", "عام") or "عام").strip(),
            "epg_id": str(data.get("epg_id", "")).strip(),
            "sort_order": _opt_int(data.get("sort_order")) or 0,
            "source_format": str(data.get("source_format", "auto") or "auto").strip().lower(),
            "source_quality_policy": str(data.get("source_quality_policy", "highest") or "highest").strip().lower(),
            "output_drm_enabled": int(data.get("output_drm_enabled", 0) or 0),
            "output_drm_key": re.sub(r"[^a-fA-F0-9]", "", str(data.get("output_drm_key", "") or "").strip())[:32],
            "output_drm_secret": str(data.get("output_drm_secret", "") or "").strip(),
            "output_required_ua": str(data.get("output_required_ua", "") or "").strip(),
            "output_required_referer": str(data.get("output_required_referer", "") or "").strip(),
            "p2p_enabled": int(data.get("p2p_enabled", 1) if data.get("p2p_enabled") is not None else 1),
            "p2p_priority_percent": _opt_int(data.get("p2p_priority_percent")),
            "p2p_peer_timeout_ms": _opt_int(data.get("p2p_peer_timeout_ms")),
            "p2p_max_peers": _opt_int(data.get("p2p_max_peers")),
            "p2p_cache_mb": _opt_int(data.get("p2p_cache_mb")),
            "p2p_rollout_percent": _opt_int(data.get("p2p_rollout_percent")),
        }

    @classmethod
    def create_channel(cls, data: dict) -> int:
        with cls._lock:
            slug = data["slug"]
            for c in cls._data["channels"]:
                if c["slug"] == slug:
                    raise ValueError(f"Channel slug '{slug}' already exists")
            new_id = max([c["id"] for c in cls._data["channels"]], default=0) + 1
            ch = cls._build_channel_record(new_id, data)
            cls._data["channels"].append(ch)
            cls.save()
            return new_id

    @classmethod
    def create_channels_bulk(cls, items: List[dict]) -> List[int]:
        with cls._lock:
            existing_slugs = {c["slug"] for c in cls._data["channels"]}
            next_id = max([c["id"] for c in cls._data["channels"]], default=0) + 1
            created_ids = []
            for data in items:
                slug = data["slug"]
                if slug in existing_slugs:
                    continue
                existing_slugs.add(slug)
                ch = cls._build_channel_record(next_id, data)
                cls._data["channels"].append(ch)
                created_ids.append(next_id)
                next_id += 1
            if created_ids:
                cls.save()
            return created_ids

    @classmethod
    def update_channel(cls, channel_id: int, updates: dict) -> bool:
        with cls._lock:
            if "slug" in updates:
                new_slug = updates["slug"]
                for other in cls._data["channels"]:
                    if other["id"] != channel_id and other["slug"] == new_slug:
                        raise ValueError(f"Channel slug '{new_slug}' already exists")
            for c in cls._data["channels"]:
                if c["id"] == channel_id:
                    for k, v in updates.items():
                        c[k] = v
                    c["updated_at"] = cls._now()
                    cls.save()
                    return True
            return False

    @classmethod
    def delete_channel(cls, channel_id: int) -> bool:
        with cls._lock:
            before = len(cls._data["channels"])
            cls._data["channels"] = [c for c in cls._data["channels"] if c["id"] != channel_id]
            cls._data["stream_logs"] = [l for l in cls._data["stream_logs"] if l.get("channel_id") != channel_id]
            if "scheduler_events" in cls._data:
                cls._data["scheduler_events"] = [e for e in cls._data["scheduler_events"] if e.get("channel_id") != channel_id]
            cls.save()
            return len(cls._data["channels"]) < before

    # Scheduler Events
    @classmethod
    def get_scheduler_events(cls) -> List[dict]:
        cls.check_reload()
        with cls._lock:
            if "scheduler_events" not in cls._data:
                cls._data["scheduler_events"] = []
            return [dict(e) for e in cls._data["scheduler_events"]]

    @classmethod
    def create_scheduler_event(cls, data: dict) -> int:
        with cls._lock:
            if "scheduler_events" not in cls._data:
                cls._data["scheduler_events"] = []
            new_id = max([e.get("id", 0) for e in cls._data["scheduler_events"]], default=0) + 1
            ev = {
                "id": new_id,
                "channel_id": int(data["channel_id"]),
                "title": data.get("title", ""),
                "source_url": data.get("source_url", "").strip(),
                "start_time": data.get("start_time", "").strip(),
                "end_time": data.get("end_time", "").strip(),
                "status": "scheduled",
                "created_at": cls._now()
            }
            cls._data["scheduler_events"].append(ev)
            cls.save()
            return new_id

    @classmethod
    def update_scheduler_event(cls, event_id: int, updates: dict) -> bool:
        with cls._lock:
            for ev in cls._data.get("scheduler_events", []):
                if ev["id"] == event_id:
                    for k, v in updates.items():
                        ev[k] = v
                    cls.save()
                    return True
            return False

    @classmethod
    def delete_scheduler_event(cls, event_id: int) -> bool:
        with cls._lock:
            if "scheduler_events" in cls._data:
                cls._data["scheduler_events"] = [e for e in cls._data["scheduler_events"] if e.get("id") != event_id]
                cls.save()
                return True
            return False

    # Users
    @classmethod
    def get_users(cls) -> List[dict]:
        cls.check_reload()
        with cls._lock:
            return [dict(u) for u in cls._data["users"]]

    @classmethod
    def get_user_by_username(cls, username: str) -> Optional[dict]:
        cls.check_reload()
        with cls._lock:
            for u in cls._data["users"]:
                if u["username"] == username:
                    return dict(u)
            return None

    @classmethod
    def is_user_subscription_valid(cls, user: Optional[dict]) -> bool:
        if not user or user.get("status") != "active":
            return False
        exp = str(user.get("exp_date", "") or "").strip()
        if not exp:
            return True
        if exp.isdigit():
            try:
                return time.time() <= int(exp)
            except Exception:
                return True
        try:
            exp_dt = datetime.strptime(exp[:10], "%Y-%m-%d")
            now_dt = datetime.strptime(datetime.now().strftime("%Y-%m-%d"), "%Y-%m-%d")
            return now_dt <= exp_dt
        except Exception:
            return True

    @classmethod
    def get_user_by_id(cls, user_id: int) -> Optional[dict]:
        cls.check_reload()
        with cls._lock:
            for u in cls._data["users"]:
                if u.get("id") == user_id:
                    return dict(u)
            return None

    @classmethod
    def get_user_by_token(cls, token: str) -> Optional[dict]:
        cls.check_reload()
        with cls._lock:
            for u in cls._data["users"]:
                if u.get("token") and hmac.compare_digest(str(u.get("token")), str(token)) and cls.is_user_subscription_valid(u):
                    return dict(u)
            return None

    @classmethod
    def create_user(
        cls,
        username: str,
        password_hash: str,
        salt: str,
        role: str = "viewer",
        status: str = "active",
        token: str = "",
        exp_date: str = "",
        max_connections: int = 0,
    ) -> int:
        if not username or "|" in username or any(c.isspace() or ord(c) < 32 for c in username):
            raise ValueError("Invalid username format")
        with cls._lock:
            for u in cls._data["users"]:
                if u["username"] == username:
                    raise ValueError(f"Username '{username}' already exists")
            new_id = max([u["id"] for u in cls._data["users"]], default=0) + 1
            try:
                mc = max(0, int(max_connections or 0))
            except Exception:
                mc = 0
            user = {
                "id": new_id,
                "username": username,
                "password_hash": password_hash,
                "salt": salt,
                "role": role,
                "status": status,
                "token": token or secrets.token_hex(20),
                "exp_date": str(exp_date or "").strip()[:10],
                "max_connections": mc,
                "created_at": cls._now()
            }
            cls._data["users"].append(user)
            cls.save()
            return new_id

    @classmethod
    def update_user(cls, username: str, updates: dict) -> bool:
        with cls._lock:
            for u in cls._data["users"]:
                if u["username"] == username:
                    for k, v in updates.items():
                        u[k] = v
                    cls.save()
                    return True
            return False

    @classmethod
    def update_user_by_id(cls, user_id: int, updates: dict) -> bool:
        with cls._lock:
            for u in cls._data["users"]:
                if u.get("id") == user_id:
                    for k, v in updates.items():
                        u[k] = v
                    cls.save()
                    return True
            return False

    @classmethod
    def delete_user(cls, user_id: int) -> bool:
        with cls._lock:
            cls._data["users"] = [u for u in cls._data["users"] if u["id"] != user_id]
            cls.save()
            return True

    @classmethod
    def export_backup(cls) -> dict:
        cls.check_reload()
        with cls._lock:
            return {
                "exported_at": cls._now(),
                "version": 2,
                "settings": dict(cls._data.get("settings", {})),
                "channels": [dict(c) for c in cls._data.get("channels", [])],
                "users": [dict(u) for u in cls._data.get("users", [])],
                "scheduler_events": [dict(e) for e in cls._data.get("scheduler_events", [])],
            }

    @classmethod
    def restore_backup(cls, payload: dict) -> dict:
        if not isinstance(payload, dict):
            raise ValueError("Invalid backup payload")
        channels = payload.get("channels")
        users = payload.get("users")
        settings = payload.get("settings")
        events = payload.get("scheduler_events", [])
        if not isinstance(channels, list) or not isinstance(users, list) or not isinstance(settings, dict):
            raise ValueError("Backup missing required sections (settings, channels, users)")
        if not users:
            raise ValueError("Backup must contain at least one user")

        with cls._lock:
            restored_channels = []
            for idx, raw_ch in enumerate(channels, start=1):
                if not isinstance(raw_ch, dict) or not raw_ch.get("slug"):
                    continue
                cid = int(raw_ch.get("id") or idx)
                ch = cls._build_channel_record(cid, raw_ch)
                restored_channels.append(ch)

            cur_jwt = cls._data.get("settings", {}).get("jwt_secret")
            new_settings = dict(settings)
            if not new_settings.get("jwt_secret"):
                new_settings["jwt_secret"] = cur_jwt or secrets.token_hex(32)
            if not new_settings.get("custom_domain") and CUSTOM_DOMAIN:
                new_settings["custom_domain"] = CUSTOM_DOMAIN
            new_settings["vps_ip"] = VPS_PUBLIC_IP

            cls._data["settings"] = new_settings
            cls._data["channels"] = restored_channels
            cls._data["users"] = [dict(u) for u in users if isinstance(u, dict) and u.get("username")]
            cls._data["scheduler_events"] = [dict(e) for e in events if isinstance(e, dict)]
            cls.save()
            return {
                "channels": len(cls._data["channels"]),
                "users": len(cls._data["users"]),
                "scheduler_events": len(cls._data["scheduler_events"]),
            }

    # Logs
    @classmethod
    def add_log(cls, channel_id: int, slug: str, level: str, message: str):
        with cls._lock:
            log_id = max([l["id"] for l in cls._data["stream_logs"]], default=0) + 1
            entry = {
                "id": log_id,
                "channel_id": channel_id,
                "channel_slug": slug,
                "level": level,
                "message": message[:1000],
                "timestamp": cls._now()
            }
            cls._data["stream_logs"].append(entry)
            if len(cls._data["stream_logs"]) > 500:
                cls._data["stream_logs"] = cls._data["stream_logs"][-500:]
            cls.save()

    @classmethod
    def get_logs(cls, channel_id: int, limit: int = 30) -> List[dict]:
        cls.check_reload()
        with cls._lock:
            logs = [dict(l) for l in cls._data["stream_logs"] if l.get("channel_id") == channel_id]
            return logs[-limit:]

def init_db():
    JsonDB.load()

init_db()

# ==============================================================================
# 6. SYSTEM METRICS COLLECTOR
# ==============================================================================

class SystemMonitor:
    _last_cpu_time = 0
    _last_cpu_stats = (0, 0)

    @classmethod
    def get_metrics(cls) -> Dict[str, Any]:
        metrics = {
            "cpu_percent": 0.0,
            "ram": {"total_gb": 0.0, "used_gb": 0.0, "free_gb": 0.0, "percent": 0.0},
            "disk": {"total_gb": 0.0, "used_gb": 0.0, "free_gb": 0.0, "percent": 0.0},
            "network": {"rx_mb": 0.0, "tx_mb": 0.0},
            "vps_ip": VPS_PUBLIC_IP,
            "custom_domain": JsonDB.get_setting("custom_domain", ""),
            "uptime_seconds": 0,
            "ffmpeg_version": "FFmpeg",
            "os_info": f"{platform.system()} {platform.release()}"
        }

        try:
            du = shutil.disk_usage(BASE_DIR)
            metrics["disk"] = {
                "total_gb": round(du.total / (1024**3), 2),
                "used_gb": round(du.used / (1024**3), 2),
                "free_gb": round(du.free / (1024**3), 2),
                "percent": round((du.used / du.total) * 100, 1) if du.total > 0 else 0
            }
        except Exception:
            pass

        if HAS_PSUTIL:
            try:
                metrics["cpu_percent"] = psutil.cpu_percent(interval=None)
                vm = psutil.virtual_memory()
                metrics["ram"] = {
                    "total_gb": round(vm.total / (1024**3), 2),
                    "used_gb": round((vm.total - vm.available) / (1024**3), 2),
                    "free_gb": round(vm.available / (1024**3), 2),
                    "percent": round(vm.percent, 1)
                }
                net = psutil.net_io_counters()
                metrics["network"]["rx_mb"] = round(net.bytes_recv / (1024**2), 1)
                metrics["network"]["tx_mb"] = round(net.bytes_sent / (1024**2), 1)
            except Exception:
                pass
        else:
            try:
                if os.path.exists("/proc/meminfo"):
                    mem = {}
                    with open("/proc/meminfo", "r") as f:
                        for line in f:
                            p = line.split(":")
                            if len(p) == 2:
                                k = p[0].strip()
                                v = p[1].strip().split()[0]
                                if v.isdigit():
                                    mem[k] = int(v) * 1024
                    total = mem.get("MemTotal", 1)
                    avail = mem.get("MemAvailable", mem.get("MemFree", 0) + mem.get("Buffers", 0) + mem.get("Cached", 0))
                    used = total - avail
                    metrics["ram"] = {
                        "total_gb": round(total / (1024**3), 2),
                        "used_gb": round(used / (1024**3), 2),
                        "free_gb": round(avail / (1024**3), 2),
                        "percent": round((used / total) * 100, 1)
                    }
            except Exception:
                pass

            try:
                if os.path.exists("/proc/stat"):
                    with open("/proc/stat", "r") as f:
                        line = f.readline()
                        parts = [int(x) for x in line.split()[1:]]
                        idle = parts[3] + (parts[4] if len(parts) > 4 else 0)
                        total = sum(parts)
                        now = time.time()
                        last_idle, last_total = cls._last_cpu_stats
                        if last_total > 0 and now - cls._last_cpu_time > 0:
                            dt = total - last_total
                            di = idle - last_idle
                            if dt > 0:
                                metrics["cpu_percent"] = max(0.0, min(100.0, round((1.0 - di / dt) * 100, 1)))
                        cls._last_cpu_stats = (idle, total)
                        cls._last_cpu_time = now
            except Exception:
                pass

        return metrics

# ==============================================================================
# 6.5 REALTIME VIEWER TRACKER (PER-STREAM & AGGREGATE ANALYTICS)
# ==============================================================================

def _is_trusted_proxy(peer_ip: str) -> bool:
    """Return True if the direct TCP peer is a local/configured reverse proxy."""
    if not peer_ip:
        return False
    extra = {p.strip() for p in os.environ.get("TRUSTED_PROXIES", "").split(",") if p.strip()}
    if peer_ip in extra:
        return True
    try:
        import ipaddress
        return ipaddress.ip_address(peer_ip.strip("[]")).is_loopback
    except ValueError:
        return False

def get_client_ip(request: Request) -> str:
    """Resolve real visitor IP only when request arrives through a trusted reverse proxy."""
    peer_ip = request.client.host if request.client else "127.0.0.1"
    if _is_trusted_proxy(peer_ip):
        cf_ip = request.headers.get("cf-connecting-ip", "").strip()
        if cf_ip:
            return cf_ip
        xff = request.headers.get("x-forwarded-for", "").split(",")[0].strip()
        if xff:
            return xff
        xri = request.headers.get("x-real-ip", "").strip()
        if xri:
            return xri
    return peer_ip


class RateLimiter:
    """Thread-safe sliding-window rate limiter keyed by client IP / action."""
    _lock = threading.Lock()
    _attempts: Dict[str, List[float]] = {}

    @classmethod
    def _prune(cls, key: str, window: int, now: float) -> List[float]:
        cutoff = now - window
        if len(cls._attempts) > 1000:
            stale = [k for k, v in cls._attempts.items() if not v or v[-1] < cutoff]
            for k in stale:
                cls._attempts.pop(k, None)
        items = [ts for ts in cls._attempts.get(key, []) if ts >= cutoff]
        if items:
            cls._attempts[key] = items
        else:
            cls._attempts.pop(key, None)
        return items

    @classmethod
    def is_blocked(cls, key: str, max_attempts: int = 8, window: int = 60) -> bool:
        now = time.time()
        with cls._lock:
            return len(cls._prune(key, window, now)) >= max_attempts

    @classmethod
    def record_failure(cls, key: str, window: int = 60) -> int:
        now = time.time()
        with cls._lock:
            items = cls._prune(key, window, now)
            items.append(now)
            cls._attempts[key] = items
            return len(items)

    @classmethod
    def reset(cls, key: str):
        with cls._lock:
            cls._attempts.pop(key, None)

    @classmethod
    def get_active_blocks(cls, window: int = 60, min_attempts: int = 5) -> List[dict]:
        now = time.time()
        cutoff = now - window
        out = []
        with cls._lock:
            for k in list(cls._attempts.keys()):
                items = [ts for ts in cls._attempts.get(k, []) if ts >= cutoff]
                if items:
                    cls._attempts[k] = items
                    if len(items) >= min_attempts:
                        out.append({
                            "key": k,
                            "attempts": len(items),
                            "last_seen": int(items[-1]),
                        })
                else:
                    cls._attempts.pop(k, None)
        out.sort(key=lambda x: x["last_seen"], reverse=True)
        return out


class AlertManager:
    """Non-blocking Telegram Bot & Webhook alert dispatcher with per-key cooldown."""
    _lock = threading.Lock()
    _last_sent: Dict[str, float] = {}

    @classmethod
    def send_alert_sync(cls, message: str) -> tuple:
        bot_token = JsonDB.get_setting("telegram_bot_token", "").strip()
        chat_id = JsonDB.get_setting("telegram_chat_id", "").strip()
        webhook_url = JsonDB.get_setting("alert_webhook_url", "").strip()

        if not (bot_token and chat_id) and not webhook_url:
            return False, "لا توجد قناة تنبيه مُعدّة (Telegram أو Webhook)"

        sent_any = False
        errors = []
        base_url = JsonDB.get_setting("custom_domain", "").strip() or CUSTOM_DOMAIN or f"http://{VPS_PUBLIC_IP}:{SERVER_PORT}"
        full_text = f"📡 IPTV Panel ({base_url})\n{message}"

        with httpx.Client(timeout=6.0) as client:
            if bot_token and chat_id:
                try:
                    tg_url = f"https://api.telegram.org/bot{urllib.parse.quote(bot_token, safe=':')}/sendMessage"
                    resp = client.post(tg_url, json={"chat_id": chat_id, "text": full_text})
                    if resp.status_code == 200:
                        sent_any = True
                    else:
                        errors.append(f"Telegram HTTP {resp.status_code}")
                except Exception as e:
                    errors.append(f"Telegram: {e}")

            if webhook_url:
                if is_safe_remote_http_url(webhook_url):
                    try:
                        resp = client.post(webhook_url, json={
                            "event": "iptv_panel_alert",
                            "domain": base_url,
                            "message": message,
                            "timestamp": datetime.now().strftime("%Y-%m-%d %H:%M:%S"),
                        })
                        if 200 <= resp.status_code < 300:
                            sent_any = True
                        else:
                            errors.append(f"Webhook HTTP {resp.status_code}")
                    except Exception as e:
                        errors.append(f"Webhook: {e}")
                else:
                    errors.append("Webhook URL غير صالح أو غير مسموح")

        return sent_any, ("; ".join(errors) if errors else "تم إرسال التنبيه بنجاح")

    @classmethod
    def send_alert(cls, event_key: str, message: str, cooldown: int = 60):
        bot_token = JsonDB.get_setting("telegram_bot_token", "").strip()
        chat_id = JsonDB.get_setting("telegram_chat_id", "").strip()
        webhook_url = JsonDB.get_setting("alert_webhook_url", "").strip()
        if not ((bot_token and chat_id) or webhook_url):
            return

        now = time.time()
        with cls._lock:
            last = cls._last_sent.get(event_key, 0.0)
            if (now - last) < cooldown:
                return
            cls._last_sent[event_key] = now

        threading.Thread(target=cls.send_alert_sync, args=(message,), daemon=True).start()


class ViewerTracker:
    """Tracks active HLS viewers per channel, continuous streams, and per-user connections."""
    _lock = threading.Lock()
    _channel_viewers: Dict[str, Dict[str, float]] = {}
    _channel_views: Dict[str, int] = {}
    # username -> {ip: {"last_seen": float, "slug": str}}
    _user_sessions: Dict[str, Dict[str, Dict[str, Any]]] = {}
    # username -> {ip: refcount} for long-lived continuous streams (.ts / VOD)
    _active_stream_slots: Dict[str, Dict[str, int]] = {}
    ACTIVE_WINDOW_SECONDS = 25  # Standard HLS polling window (clients pull segments every 2-6s)

    @classmethod
    def record_activity(cls, slug: str, client_ip: str, username: Optional[str] = None):
        if not slug or not client_ip:
            return
        now = time.time()
        with cls._lock:
            if slug not in cls._channel_viewers:
                cls._channel_viewers[slug] = {}
            cls._channel_viewers[slug][client_ip] = now
            cls._channel_views[slug] = cls._channel_views.get(slug, 0) + 1
            if username:
                if username not in cls._user_sessions:
                    cls._user_sessions[username] = {}
                cls._user_sessions[username][client_ip] = {"last_seen": now, "slug": slug}

    @classmethod
    def acquire_stream_slot(cls, slug: str, client_ip: str, username: Optional[str] = None):
        if not client_ip:
            return
        now = time.time()
        with cls._lock:
            if slug:
                if slug not in cls._channel_viewers:
                    cls._channel_viewers[slug] = {}
                cls._channel_viewers[slug][client_ip] = now
                cls._channel_views[slug] = cls._channel_views.get(slug, 0) + 1
            if username:
                slots = cls._active_stream_slots.setdefault(username, {})
                slots[client_ip] = slots.get(client_ip, 0) + 1
                sess = cls._user_sessions.setdefault(username, {})
                sess[client_ip] = {"last_seen": now, "slug": slug or "xtream"}

    @classmethod
    def release_stream_slot(cls, client_ip: str, username: Optional[str] = None):
        if not username or not client_ip:
            return
        with cls._lock:
            slots = cls._active_stream_slots.get(username)
            if slots and client_ip in slots:
                new_cnt = slots[client_ip] - 1
                if new_cnt <= 0:
                    slots.pop(client_ip, None)
                    if not slots:
                        cls._active_stream_slots.pop(username, None)
                    sess = cls._user_sessions.get(username)
                    if sess:
                        sess.pop(client_ip, None)
                        if not sess:
                            cls._user_sessions.pop(username, None)
                else:
                    slots[client_ip] = new_cnt

    @classmethod
    def clear_channel(cls, slug: str):
        if not slug:
            return
        with cls._lock:
            cls._channel_viewers.pop(slug, None)
            cls._channel_views.pop(slug, None)

    @classmethod
    def kick_session(cls, username: str, client_ip: str) -> bool:
        removed = False
        with cls._lock:
            if username:
                sess = cls._user_sessions.get(username)
                if sess and client_ip in sess:
                    sess.pop(client_ip, None)
                    removed = True
                    if not sess:
                        cls._user_sessions.pop(username, None)
                slots = cls._active_stream_slots.get(username)
                if slots and client_ip in slots:
                    slots.pop(client_ip, None)
                    removed = True
                    if not slots:
                        cls._active_stream_slots.pop(username, None)
            for slug in list(cls._channel_viewers.keys()):
                if client_ip in cls._channel_viewers[slug]:
                    cls._channel_viewers[slug].pop(client_ip, None)
                    removed = True
        return removed

    @classmethod
    def _prune_locked(cls, cutoff: float):
        for slug in list(cls._channel_viewers.keys()):
            viewers = cls._channel_viewers[slug]
            pruned = {ip: t for ip, t in viewers.items() if t >= cutoff}
            if pruned:
                cls._channel_viewers[slug] = pruned
            else:
                cls._channel_viewers.pop(slug, None)
        for uname in list(cls._user_sessions.keys()):
            sess = cls._user_sessions[uname]
            active_slots = cls._active_stream_slots.get(uname, {})
            pruned_u = {
                ip: info for ip, info in sess.items()
                if info.get("last_seen", 0) >= cutoff or active_slots.get(ip, 0) > 0
            }
            if pruned_u:
                cls._user_sessions[uname] = pruned_u
            else:
                cls._user_sessions.pop(uname, None)

    @classmethod
    def _active_ips_for_user_locked(cls, username: str) -> set:
        ips = set(cls._user_sessions.get(username, {}).keys())
        ips.update(ip for ip, cnt in cls._active_stream_slots.get(username, {}).items() if cnt > 0)
        return ips

    @classmethod
    def get_user_active_count(cls, username: str) -> int:
        if not username:
            return 0
        cutoff = time.time() - cls.ACTIVE_WINDOW_SECONDS
        with cls._lock:
            cls._prune_locked(cutoff)
            return len(cls._active_ips_for_user_locked(username))

    @classmethod
    def is_user_connection_allowed(cls, username: str, client_ip: str, max_connections: int) -> bool:
        try:
            limit = int(max_connections or 0)
        except Exception:
            limit = 0
        if limit <= 0 or not username:
            return True
        cutoff = time.time() - cls.ACTIVE_WINDOW_SECONDS
        with cls._lock:
            cls._prune_locked(cutoff)
            active_ips = cls._active_ips_for_user_locked(username)
            if client_ip in active_ips:
                return True
            return len(active_ips) < limit

    @classmethod
    def get_active_user_sessions(cls) -> Dict[str, List[dict]]:
        cutoff = time.time() - cls.ACTIVE_WINDOW_SECONDS
        with cls._lock:
            cls._prune_locked(cutoff)
            out = {}
            all_users = set(cls._user_sessions.keys()) | set(cls._active_stream_slots.keys())
            for uname in all_users:
                sess = cls._user_sessions.get(uname, {})
                slots = cls._active_stream_slots.get(uname, {})
                ips = set(sess.keys()) | set(slots.keys())
                out[uname] = [
                    {
                        "ip": ip,
                        "slug": sess.get(ip, {}).get("slug", "xtream"),
                        "streams": slots.get(ip, 0)
                    }
                    for ip in ips
                ]
            return out

    @classmethod
    def get_channel_viewers(cls, slug: str) -> int:
        cutoff = time.time() - cls.ACTIVE_WINDOW_SECONDS
        with cls._lock:
            viewers = cls._channel_viewers.get(slug, {})
            active = {ip: t for ip, t in viewers.items() if t >= cutoff}
            if active:
                cls._channel_viewers[slug] = active
            else:
                cls._channel_viewers.pop(slug, None)
            return len(active)

    @classmethod
    def get_total_viewers(cls) -> int:
        cutoff = time.time() - cls.ACTIVE_WINDOW_SECONDS
        with cls._lock:
            cls._prune_locked(cutoff)
            return sum(len(v) for v in cls._channel_viewers.values())

    @classmethod
    def get_unique_ips_count(cls) -> int:
        cutoff = time.time() - cls.ACTIVE_WINDOW_SECONDS
        unique_ips = set()
        with cls._lock:
            cls._prune_locked(cutoff)
            for viewers in cls._channel_viewers.values():
                unique_ips.update(viewers.keys())
            return len(unique_ips)

    @classmethod
    def get_channel_total_views(cls, slug: str) -> int:
        with cls._lock:
            return cls._channel_views.get(slug, 0)

    @classmethod
    def get_all_channel_stats(cls) -> Dict[str, Any]:
        cutoff = time.time() - cls.ACTIVE_WINDOW_SECONDS
        stats = {}
        with cls._lock:
            cls._prune_locked(cutoff)
            for slug, viewers in cls._channel_viewers.items():
                active_list = list(viewers.keys())
                stats[slug] = {
                    "live_viewers": len(active_list),
                    "total_views": cls._channel_views.get(slug, 0),
                    "ips": active_list[:10]
                }
        return stats

from collections import deque as _deque

class P2PManager:
    """
    Real P2P WebRTC Swarm Signaling Tracker + Bandwidth Telemetry Engine.
    - Tracks live WebRTC peers per (channel_slug, quality, info_hash) swarm.
    - Measures actual VPS HTTP egress bytes served in serve_live_stream.
    - Records real P2P vs HTTP bytes, HTTP fallbacks, and errors reported by P2P players.
    """
    _lock = threading.RLock()
    _swarms: Dict[str, Dict[str, dict]] = {}
    _ws_index: Dict[int, tuple] = {}
    _events = _deque(maxlen=20000)
    _all_time: Dict[tuple, dict] = {}
    _recent_errors = _deque(maxlen=100)

    PERIOD_SECONDS = {
        "1h": 3600,
        "24h": 86400,
        "7d": 7 * 86400,
        "all": None,
    }

    @classmethod
    def get_global_settings(cls) -> dict:
        def _int(k, d, lo, hi):
            try:
                return max(lo, min(hi, int(JsonDB.get_setting(k, str(d)) or d)))
            except Exception:
                return d
        return {
            "p2p_enabled": JsonDB.get_setting("p2p_enabled", "1").strip() == "1",
            "p2p_priority_percent": _int("p2p_priority_percent", 85, 0, 100),
            "p2p_peer_timeout_ms": _int("p2p_peer_timeout_ms", 3500, 500, 30000),
            "p2p_max_peers": _int("p2p_max_peers", 20, 1, 100),
            "p2p_cache_mb": _int("p2p_cache_mb", 100, 10, 1024),
            "p2p_cache_ttl_sec": _int("p2p_cache_ttl_sec", 120, 10, 3600),
            "p2p_rollout_percent": _int("p2p_rollout_percent", 100, 0, 100),
            "p2p_trackers": JsonDB.get_setting("p2p_trackers", "").strip(),
            "p2p_stun_servers": JsonDB.get_setting("p2p_stun_servers", "stun:stun.l.google.com:19302,stun:stun1.l.google.com:19302").strip(),
            "p2p_turn_url": JsonDB.get_setting("p2p_turn_url", "").strip(),
            "p2p_turn_user": JsonDB.get_setting("p2p_turn_user", "").strip(),
            "p2p_turn_pass": JsonDB.get_setting("p2p_turn_pass", "").strip(),
        }

    @classmethod
    def get_channel_p2p_config(cls, ch: Optional[dict], ws_base_url: str, client_ip: str = "", token: str = "") -> dict:
        g = cls.get_global_settings()
        if not ch:
            return {"enabled": False, "reason": "channel_not_found"}

        ch_enabled = bool(int(ch.get("p2p_enabled", 1) if ch.get("p2p_enabled") is not None else 1))
        enabled = g["p2p_enabled"] and ch_enabled

        def _ch_int(key, default_val, lo, hi):
            v = ch.get(key)
            if v in (None, "", "null"):
                return default_val
            try:
                return max(lo, min(hi, int(v)))
            except Exception:
                return default_val

        rollout = _ch_int("p2p_rollout_percent", g["p2p_rollout_percent"], 0, 100)
        if enabled and rollout < 100 and client_ip:
            bucket = int(hashlib.md5(f"{ch.get('slug','')}:{client_ip}".encode("utf-8")).hexdigest()[:8], 16) % 100
            if bucket >= rollout:
                enabled = False

        slug = re.sub(r"[^a-zA-Z0-9_-]", "", str(ch.get("slug", "")))
        priority_pct = _ch_int("p2p_priority_percent", g["p2p_priority_percent"], 0, 100)
        timeout_ms = _ch_int("p2p_peer_timeout_ms", g["p2p_peer_timeout_ms"], 500, 30000)
        max_peers = _ch_int("p2p_max_peers", g["p2p_max_peers"], 1, 100)
        cache_mb = _ch_int("p2p_cache_mb", g["p2p_cache_mb"], 10, 1024)

        qs = f"?slug={urllib.parse.quote(slug)}"
        if token:
            qs += f"&token={urllib.parse.quote(token)}"
        local_tracker = f"{ws_base_url.rstrip('/')}/p2p/tracker{qs}"

        trackers = [local_tracker]
        if g["p2p_trackers"]:
            for t in re.split(r"[\s,]+", g["p2p_trackers"]):
                t = t.strip()
                if (t.startswith("wss://") or t.startswith("ws://")) and t not in trackers:
                    trackers.append(t)

        ice_servers = []
        for s in re.split(r"[\s,]+", g["p2p_stun_servers"]):
            s = s.strip()
            if s.startswith("stun:"):
                ice_servers.append({"urls": s})
        if g["p2p_turn_url"]:
            turn_entry = {"urls": g["p2p_turn_url"]}
            if g["p2p_turn_user"]:
                turn_entry["username"] = g["p2p_turn_user"]
            if g["p2p_turn_pass"]:
                turn_entry["credential"] = g["p2p_turn_pass"]
            ice_servers.append(turn_entry)

        # Convert cache_mb to approximate HLS segment count (~1.5 MB avg per 4s segment)
        cached_segments = max(10, min(500, int((cache_mb * 1024) / 1500)))
        simultaneous = max(1, min(6, 1 + (priority_pct // 25)))

        return {
            "enabled": enabled,
            "channel_slug": slug,
            "swarm_id": f"iptv_p2p_{slug}",
            "trackers": trackers,
            "ice_servers": ice_servers,
            "p2p_priority_percent": priority_pct,
            "peer_timeout_ms": timeout_ms,
            "max_peers": max_peers,
            "simultaneous_p2p_downloads": simultaneous,
            "cache_mb": cache_mb,
            "cached_segments_count": cached_segments,
            "cache_ttl_sec": g["p2p_cache_ttl_sec"],
            "rollout_percent": rollout,
        }

    @classmethod
    def register_peer(cls, info_hash: str, peer_id: str, ws: Any, slug: str = "", quality: str = "default"):
        now = time.time()
        with cls._lock:
            old = cls._ws_index.get(id(ws))
            if old and old != (info_hash, peer_id):
                old_ih, old_pid = old
                if old_ih in cls._swarms:
                    cls._swarms[old_ih].pop(old_pid, None)
                    if not cls._swarms[old_ih]:
                        cls._swarms.pop(old_ih, None)
            swarm = cls._swarms.setdefault(info_hash, {})
            existing = swarm.get(peer_id)
            swarm[peer_id] = {
                "ws": ws,
                "slug": slug or (existing.get("slug") if existing else ""),
                "quality": quality or (existing.get("quality") if existing else "default"),
                "connected_at": existing["connected_at"] if existing else now,
                "last_seen": now,
            }
            cls._ws_index[id(ws)] = (info_hash, peer_id)

    @classmethod
    def unregister_ws(cls, ws: Any):
        with cls._lock:
            entry = cls._ws_index.pop(id(ws), None)
            if not entry:
                return
            info_hash, peer_id = entry
            swarm = cls._swarms.get(info_hash)
            if swarm:
                cur = swarm.get(peer_id)
                if cur and cur.get("ws") is ws:
                    swarm.pop(peer_id, None)
                if not swarm:
                    cls._swarms.pop(info_hash, None)

    @classmethod
    def get_swarm_targets(cls, info_hash: str, exclude_peer_id: str, limit: int = 10) -> List[tuple]:
        with cls._lock:
            swarm = cls._swarms.get(info_hash, {})
            out = [
                (pid, pinfo["ws"])
                for pid, pinfo in swarm.items()
                if pid != exclude_peer_id and pinfo.get("ws") is not None
            ]
            return out[:limit]

    @classmethod
    def get_peer_ws(cls, info_hash: str, peer_id: str):
        with cls._lock:
            pinfo = cls._swarms.get(info_hash, {}).get(peer_id)
            return pinfo.get("ws") if pinfo else None

    @classmethod
    def get_swarm_counts(cls, info_hash: str) -> int:
        with cls._lock:
            return len(cls._swarms.get(info_hash, {}))

    @classmethod
    def record_vps_http_bytes(cls, slug: str, num_bytes: int, quality: str = "default"):
        if not slug or num_bytes <= 0:
            return
        now = time.time()
        q = str(quality or "default").strip() or "default"
        with cls._lock:
            cls._events.append((now, slug, q, int(num_bytes), 0, 0, 0, 0, 0))
            rec = cls._all_time.setdefault((slug, q), {
                "vps_http_bytes": 0, "p2p_bytes": 0, "client_http_bytes": 0,
                "fallbacks": 0, "p2p_errors": 0, "segment_errors": 0
            })
            rec["vps_http_bytes"] += int(num_bytes)

    @classmethod
    def record_client_telemetry(
        cls,
        slug: str,
        quality: str = "default",
        p2p_bytes: int = 0,
        client_http_bytes: int = 0,
        fallbacks: int = 0,
        p2p_errors: int = 0,
        segment_errors: int = 0,
        error_detail: str = "",
    ):
        if not slug:
            return
        now = time.time()
        q = str(quality or "default").strip() or "default"
        p2p_b = max(0, int(p2p_bytes or 0))
        http_b = max(0, int(client_http_bytes or 0))
        fb = max(0, int(fallbacks or 0))
        pe = max(0, int(p2p_errors or 0))
        se = max(0, int(segment_errors or 0))
        with cls._lock:
            cls._events.append((now, slug, q, 0, p2p_b, http_b, fb, pe, se))
            rec = cls._all_time.setdefault((slug, q), {
                "vps_http_bytes": 0, "p2p_bytes": 0, "client_http_bytes": 0,
                "fallbacks": 0, "p2p_errors": 0, "segment_errors": 0
            })
            rec["p2p_bytes"] += p2p_b
            rec["client_http_bytes"] += http_b
            rec["fallbacks"] += fb
            rec["p2p_errors"] += pe
            rec["segment_errors"] += se
            if error_detail:
                cls._recent_errors.appendleft({
                    "ts": time.strftime("%Y-%m-%d %H:%M:%S", time.localtime(now)),
                    "slug": slug,
                    "quality": q,
                    "detail": str(error_detail)[:200],
                })

    @classmethod
    def get_stats(cls, period: str = "24h", slug_filter: str = "", quality_filter: str = "") -> dict:
        now = time.time()
        win = cls.PERIOD_SECONDS.get(period, 86400)
        cutoff = (now - win) if win is not None else None
        sf = str(slug_filter or "").strip()
        qf = str(quality_filter or "").strip()

        by_key: Dict[tuple, dict] = {}
        peers_by_slug: Dict[str, int] = {}
        total_peers = 0

        with cls._lock:
            for ih, swarm in cls._swarms.items():
                for pid, pinfo in swarm.items():
                    pslug = pinfo.get("slug") or ih
                    pq = pinfo.get("quality") or "default"
                    if sf and pslug != sf:
                        continue
                    if qf and pq != qf:
                        continue
                    total_peers += 1
                    peers_by_slug[pslug] = peers_by_slug.get(pslug, 0) + 1

            if cutoff is None:
                for (s, q), rec in cls._all_time.items():
                    if sf and s != sf:
                        continue
                    if qf and q != qf:
                        continue
                    by_key[(s, q)] = dict(rec)
            else:
                for ts, s, q, vps_b, p2p_b, ch_b, fb, pe, se in cls._events:
                    if ts < cutoff:
                        continue
                    if sf and s != sf:
                        continue
                    if qf and q != qf:
                        continue
                    rec = by_key.setdefault((s, q), {
                        "vps_http_bytes": 0, "p2p_bytes": 0, "client_http_bytes": 0,
                        "fallbacks": 0, "p2p_errors": 0, "segment_errors": 0
                    })
                    rec["vps_http_bytes"] += vps_b
                    rec["p2p_bytes"] += p2p_b
                    rec["client_http_bytes"] += ch_b
                    rec["fallbacks"] += fb
                    rec["p2p_errors"] += pe
                    rec["segment_errors"] += se

            recent_errs = [
                e for e in cls._recent_errors
                if (not sf or e["slug"] == sf) and (not qf or e["quality"] == qf)
            ][:20]

        tot_vps = sum(r["vps_http_bytes"] for r in by_key.values())
        tot_p2p = sum(r["p2p_bytes"] for r in by_key.values())
        tot_ch = sum(r["client_http_bytes"] for r in by_key.values())
        tot_fb = sum(r["fallbacks"] for r in by_key.values())
        tot_pe = sum(r["p2p_errors"] for r in by_key.values())
        tot_se = sum(r["segment_errors"] for r in by_key.values())

        denom = tot_p2p + tot_vps
        saved_pct = round((tot_p2p / denom) * 100.0, 2) if denom > 0 else None

        rows = []
        for (s, q), r in sorted(by_key.items(), key=lambda kv: kv[1]["p2p_bytes"] + kv[1]["vps_http_bytes"], reverse=True):
            d = r["p2p_bytes"] + r["vps_http_bytes"]
            rows.append({
                "slug": s,
                "quality": q,
                "peers": peers_by_slug.get(s, 0),
                "p2p_bytes": r["p2p_bytes"],
                "vps_http_bytes": r["vps_http_bytes"],
                "client_http_bytes": r["client_http_bytes"],
                "saved_percent": round((r["p2p_bytes"] / d) * 100.0, 2) if d > 0 else None,
                "fallbacks": r["fallbacks"],
                "p2p_errors": r["p2p_errors"],
                "segment_errors": r["segment_errors"],
            })

        return {
            "period": period,
            "settings": cls.get_global_settings(),
            "totals": {
                "connected_peers": total_peers,
                "p2p_bytes": tot_p2p,
                "vps_http_bytes": tot_vps,
                "client_http_bytes": tot_ch,
                "saved_percent": saved_pct,
                "http_fallbacks": tot_fb,
                "p2p_errors": tot_pe,
                "segment_errors": tot_se,
            },
            "breakdown": rows,
            "recent_errors": recent_errs,
        }

# ==============================================================================
# 7. URL VALIDATION, SANITIZATION & FFMPEG STREAM SUPERVISOR
# ==============================================================================

def _is_blocked_ip(ip_obj) -> bool:
    return (
        ip_obj.is_private
        or ip_obj.is_loopback
        or ip_obj.is_link_local
        or ip_obj.is_multicast
        or ip_obj.is_reserved
        or ip_obj.is_unspecified
    )

def _is_blocked_metadata_host(host: str) -> bool:
    import ipaddress
    import socket
    if not host:
        return True
    h = host.strip().lower().strip("[]").rstrip(".")
    if not h or h in ("localhost", "169.254.169.254", "metadata.google.internal") or h.endswith((".local", ".internal", ".localhost")):
        return True
    try:
        return _is_blocked_ip(ipaddress.ip_address(h))
    except ValueError:
        pass
    try:
        infos = socket.getaddrinfo(h, None, proto=socket.IPPROTO_TCP)
        for info in infos:
            addr = info[4][0].split("%")[0]
            if _is_blocked_ip(ipaddress.ip_address(addr)):
                return True
    except Exception:
        return True
    return False

def is_safe_remote_http_url(url: str) -> bool:
    if not url or not isinstance(url, str):
        return False
    try:
        parsed = urllib.parse.urlparse(url.strip())
        if parsed.scheme.lower() not in ("http", "https"):
            return False
        if not parsed.hostname or _is_blocked_metadata_host(parsed.hostname):
            return False
        return True
    except Exception:
        return False

def is_safe_stream_source_url(url: str) -> bool:
    if not url or not isinstance(url, str):
        return False
    u = url.strip()
    if any(ch in u for ch in ("\r", "\n", "\x00")):
        return False
    try:
        parsed = urllib.parse.urlparse(u)
        scheme = parsed.scheme.lower()
        if scheme not in ("http", "https", "rtmp", "rtmps", "rtsp", "udp", "srt", "tcp"):
            return False
        if parsed.hostname and _is_blocked_metadata_host(parsed.hostname):
            return False
        return True
    except Exception:
        return False

def sanitize_http_header_value(val: str) -> str:
    return re.sub(r"[\r\n\x00]+", " ", str(val or "")).strip()

def sanitize_ffmpeg_color(val: str, default: str = "white") -> str:
    s = str(val or "").strip()
    if re.fullmatch(r"[a-zA-Z0-9_#@.]+", s):
        return s
    return default

def escape_ffmpeg_filter_path(path: str) -> str:
    s = str(path or "").replace("\\", "\\\\")
    s = s.replace(":", "\\:").replace("'", "\\'").replace(",", "\\,").replace("[", "\\[").replace("]", "\\]")
    return s

class StreamSupervisor:
    """Manages FFmpeg streaming subprocesses, auto-reconnection, failover, freeze-detection, and watchdog."""
    _processes: Dict[int, subprocess.Popen] = {}
    _lock = threading.RLock()
    _stop_watchdog = False
    _watchdog_thread: Optional[threading.Thread] = None
    _started_at: Dict[int, float] = {}
    _failure_history: Dict[int, List[float]] = {}
    _backoff_until: Dict[int, float] = {}
    _using_fallback: Dict[int, bool] = {}
    _last_cleanup_ts: float = 0.0
    _probe_cache: Dict[str, tuple] = {}

    @classmethod
    def clean_slug(cls, slug: str) -> str:
        return re.sub(r"[^a-zA-Z0-9_\-]", "", slug or "")

    @classmethod
    def log_channel_event(cls, channel_id: int, slug: str, level: str, message: str):
        try:
            JsonDB.add_log(channel_id, slug, level, message)
        except Exception:
            pass

    @classmethod
    def get_font_file(cls) -> str:
        """Find the best available font for Arabic and Unicode text overlay."""
        candidates = [
            "/system/fonts/NotoNaskhArabic-Bold.ttf",
            "/system/fonts/NotoNaskhArabic-Regular.ttf",
            "/system/fonts/DroidSans-Bold.ttf",
            "/system/fonts/DroidSans.ttf",
            "/usr/share/fonts/truetype/noto/NotoNaskhArabic-Bold.ttf",
            "/usr/share/fonts/truetype/noto/NotoSansArabic-Bold.ttf",
            "/usr/share/fonts/truetype/dejavu/DejaVuSans-Bold.ttf",
            "/usr/share/fonts/truetype/freefont/FreeSansBold.ttf",
            "/data/data/com.termux/files/usr/share/fonts/TTF/DejaVuSans.ttf"
        ]
        for c in candidates:
            if os.path.exists(c) and os.path.getsize(c) > 500:
                return c
        all_sys = glob.glob("/system/fonts/*.ttf")
        if all_sys:
            return all_sys[0]
        return ""

    @classmethod
    def prepare_logo(cls, slug: str, logo_url: str) -> Optional[str]:
        """Download remote logo or return verified local path in LOGOS_DIR."""
        if not logo_url or not logo_url.strip():
            return None
        logo_url = logo_url.strip()

        # Allow local uploaded files strictly inside LOGOS_DIR
        logos_base = os.path.abspath(LOGOS_DIR)
        candidate_abs = os.path.abspath(logo_url)
        try:
            if os.path.commonpath([logos_base, candidate_abs]) == logos_base:
                if os.path.isfile(candidate_abs) and os.path.getsize(candidate_abs) > 50:
                    return candidate_abs
        except ValueError:
            pass

        if not is_safe_remote_http_url(logo_url):
            return None

        parsed_path = urllib.parse.urlparse(logo_url).path
        ext = os.path.splitext(parsed_path)[1].lower()
        if ext not in [".png", ".jpg", ".jpeg", ".webp", ".gif", ".mp4", ".webm", ".mkv", ".mov", ".avi"]:
            ext = ".png"

        url_hash = hashlib.sha256(logo_url.encode("utf-8")).hexdigest()[:10]
        safe_slug = cls.clean_slug(slug) or "logo"
        local_path = os.path.join(LOGOS_DIR, f"{safe_slug}_{url_hash}_logo{ext}")

        # Check existing cache keyed by URL hash
        if os.path.isfile(local_path) and os.path.getsize(local_path) > 100:
            return local_path

        def _is_valid_media_file(fpath: str) -> bool:
            if not os.path.isfile(fpath) or os.path.getsize(fpath) <= 50:
                return False
            try:
                with open(fpath, "rb") as f:
                    head = f.read(64).lstrip().lower()
                if head.startswith((b"<!doctype", b"<html", b"<xml")):
                    return False
                return True
            except Exception:
                return False

        # Method 1: curl (handles CDN redirects reliably)
        try:
            res = subprocess.run(
                ["curl", "-sSL", "--proto", "=http,https", "-m", "12", "-A", "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36", "-o", local_path, logo_url],
                stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL, timeout=14
            )
            if res.returncode == 0 and _is_valid_media_file(local_path):
                return local_path
        except Exception:
            pass

        # Method 2: urllib
        try:
            req = urllib.request.Request(
                logo_url,
                headers={
                    "User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/122.0.0.0 Safari/537.36",
                    "Accept": "image/avif,image/webp,image/apng,image/*,*/*;q=0.8"
                }
            )
            with urllib.request.urlopen(req, timeout=14) as resp:
                ctype = (resp.headers.get("Content-Type") or "").lower()
                if "text/html" in ctype:
                    return None
                data = resp.read(25 * 1024 * 1024)
                if len(data) > 50 and not data[:64].lstrip().lower().startswith((b"<!doctype", b"<html")):
                    with open(local_path, "wb") as f:
                        f.write(data)
                    return local_path
        except Exception:
            pass

        if _is_valid_media_file(local_path):
            return local_path
        try:
            if os.path.exists(local_path):
                os.remove(local_path)
        except Exception:
            pass
        return None

    @staticmethod
    def reshape_arabic(text: str) -> str:
        """Reshape Arabic text and reverse RTL direction for FFmpeg drawtext / FreeType."""
        if not text:
            return text
        text = re.sub(r"[\u064B-\u065F\u0670]", "", text)
        has_arabic = any("\u0600" <= c <= "\u06FF" for c in text)
        if not has_arabic:
            return text

        forms = {
            "\u0621": ("\uFE80", "\uFE80", "\uFE80", "\uFE80"),
            "\u0622": ("\uFE81", "\uFE82", "\uFE81", "\uFE82"),
            "\u0623": ("\uFE83", "\uFE84", "\uFE83", "\uFE84"),
            "\u0624": ("\uFE85", "\uFE86", "\uFE85", "\uFE86"),
            "\u0625": ("\uFE87", "\uFE88", "\uFE87", "\uFE88"),
            "\u0626": ("\uFE89", "\uFE8A", "\uFE8B", "\uFE8C"),
            "\u0627": ("\uFE8D", "\uFE8E", "\uFE8D", "\uFE8E"),
            "\u0628": ("\uFE8F", "\uFE90", "\uFE91", "\uFE92"),
            "\u0629": ("\uFE93", "\uFE94", "\uFE93", "\uFE94"),
            "\u062A": ("\uFE95", "\uFE96", "\uFE97", "\uFE98"),
            "\u062B": ("\uFE99", "\uFE9A", "\uFE9B", "\uFE9C"),
            "\u062C": ("\uFE9D", "\uFE9E", "\uFE9F", "\uFEA0"),
            "\u062D": ("\uFEA1", "\uFEA2", "\uFEA3", "\uFEA4"),
            "\u062E": ("\uFEA5", "\uFEA6", "\uFEA7", "\uFEA8"),
            "\u062F": ("\uFEA9", "\uFEAA", "\uFEA9", "\uFEAA"),
            "\u0630": ("\uFEAB", "\uFEAC", "\uFEAB", "\uFEAC"),
            "\u0631": ("\uFEAD", "\uFEAE", "\uFEAD", "\uFEAE"),
            "\u0632": ("\uFEAF", "\uFEB0", "\uFEAF", "\uFEB0"),
            "\u0633": ("\uFEB1", "\uFEB2", "\uFEB3", "\uFEB4"),
            "\u0634": ("\uFEB5", "\uFEB6", "\uFEB7", "\uFEB8"),
            "\u0635": ("\uFEB9", "\uFEBA", "\uFEBB", "\uFEBC"),
            "\u0636": ("\uFEBD", "\uFEBE", "\uFEBF", "\uFEC0"),
            "\u0637": ("\uFEC1", "\uFEC2", "\uFEC3", "\uFEC4"),
            "\u0638": ("\uFEC5", "\uFEC6", "\uFEC7", "\uFEC8"),
            "\u0639": ("\uFEC9", "\uFECA", "\uFECB", "\uFECC"),
            "\u063A": ("\uFECD", "\uFECE", "\uFECF", "\uFED0"),
            "\u0641": ("\uFED1", "\uFED2", "\uFED3", "\uFED4"),
            "\u0642": ("\uFED5", "\uFED6", "\uFED7", "\uFED8"),
            "\u0643": ("\uFED9", "\uFEDA", "\uFEDB", "\uFEDC"),
            "\u0644": ("\uFEDD", "\uFEDE", "\uFEDF", "\uFEE0"),
            "\u0645": ("\uFEE1", "\uFEE2", "\uFEE3", "\uFEE4"),
            "\u0646": ("\uFEE5", "\uFEE6", "\uFEE7", "\uFEE8"),
            "\u0647": ("\uFEE9", "\uFEEA", "\uFEEB", "\uFEEC"),
            "\u0648": ("\uFEED", "\uFEEE", "\uFEED", "\uFEEE"),
            "\u0649": ("\uFEEF", "\uFEF0", "\uFEEF", "\uFEF0"),
            "\u064A": ("\uFEF1", "\uFEF2", "\uFEF3", "\uFEF4"),
            "\u067E": ("\uFB56", "\uFB57", "\uFB58", "\uFB59"),
            "\u0686": ("\uFB7A", "\uFB7B", "\uFB7C", "\uFB7D"),
            "\u0698": ("\uFB8A", "\uFB8B", "\uFB8A", "\uFB8B"),
            "\u06AF": ("\uFB92", "\uFB93", "\uFB94", "\uFB95"),
        }
        non_conn = {"\u0621", "\u0622", "\u0623", "\u0624", "\u0625", "\u0627", "\u0629", "\u062F", "\u0630", "\u0631", "\u0632", "\u0648", "\u0649", "\u0698"}
        lam_alef = {
            ("\u0644", "\u0622"): ("\uFEF5", "\uFEF6"),
            ("\u0644", "\u0623"): ("\uFEF7", "\uFEF8"),
            ("\u0644", "\u0625"): ("\uFEF9", "\uFEFA"),
            ("\u0644", "\u0627"): ("\uFEFB", "\uFEFC"),
        }

        tokens = re.findall(r"[\u0600-\u06FF]+|[^\u0600-\u06FF]+", text)
        processed_tokens = []

        for token in tokens:
            if any("\u0600" <= c <= "\u06FF" for c in token):
                t_chars = list(token)
                t_len = len(t_chars)
                merged = []
                idx = 0
                while idx < t_len:
                    if idx + 1 < t_len and (t_chars[idx], t_chars[idx + 1]) in lam_alef:
                        merged.append(("LA", (t_chars[idx], t_chars[idx + 1])))
                        idx += 2
                    else:
                        merged.append(("CHAR", t_chars[idx]))
                        idx += 1

                m_len = len(merged)
                shaped = []
                for j in range(m_len):
                    kind, val = merged[j]
                    prev_conn = False
                    if j > 0:
                        p_kind, p_val = merged[j - 1]
                        last_c = p_val[1] if p_kind == "LA" else p_val
                        if last_c in forms and last_c not in non_conn:
                            prev_conn = True

                    next_conn = False
                    if j < m_len - 1:
                        n_kind, n_val = merged[j + 1]
                        first_c = n_val[0] if n_kind == "LA" else n_val
                        if first_c in forms:
                            next_conn = True

                    if kind == "LA":
                        iso, fin = lam_alef[val]
                        shaped.append(fin if prev_conn else iso)
                    else:
                        c = val
                        if c in forms:
                            iso, fin, ini, med = forms[c]
                            if c in non_conn:
                                shaped.append(fin if prev_conn else iso)
                            else:
                                if prev_conn and next_conn:
                                    shaped.append(med)
                                elif prev_conn:
                                    shaped.append(fin)
                                elif next_conn:
                                    shaped.append(ini)
                                else:
                                    shaped.append(iso)
                        else:
                            shaped.append(c)

                processed_tokens.append("".join(reversed(shaped)))
            else:
                processed_tokens.append(token)

        return "".join(reversed(processed_tokens))

    @classmethod
    def prepare_text(cls, slug: str, overlay_text: str, suffix: str = "text") -> Optional[str]:
        """Save text overlay to local textfile for FFmpeg drawtext."""
        if not overlay_text or not overlay_text.strip():
            return None
        safe_slug = cls.clean_slug(slug) or "channel"
        text_path = os.path.join(LOGOS_DIR, f"{safe_slug}_{suffix}.txt")
        content = overlay_text.strip()
        if not FFMPEG_HAS_DRAWTEXT_SHAPING:
            content = cls.reshape_arabic(content)
        try:
            with open(text_path, "w", encoding="utf-8") as f:
                f.write(content)
            return text_path
        except Exception:
            return None

    @classmethod
    def _normalize_clearkey(cls, raw: str) -> str:
        cleaned = str(raw or "").strip().replace("-", "")
        return re.sub(r"[^a-fA-F0-9:,]", "", cleaned)

    @classmethod
    def prepare_output_drm(cls, channel: dict) -> Optional[str]:
        """Generate/persist AES-128 key & FFmpeg hls_key_info_file when Output DRM is enabled."""
        if not bool(channel.get("output_drm_enabled", 0)):
            return None
        safe_slug = cls.clean_slug(channel.get("slug", ""))
        if not safe_slug:
            return None
        key_hex = re.sub(r"[^a-fA-F0-9]", "", str(channel.get("output_drm_key", "") or ""))
        if len(key_hex) != 32:
            key_hex = secrets.token_hex(16)
            cid = channel.get("id")
            if cid:
                try:
                    JsonDB.update_channel(int(cid), {"output_drm_key": key_hex})
                except Exception:
                    pass
        drm_dir = os.path.join(DATA_DIR, "drm_keys", safe_slug)
        os.makedirs(drm_dir, exist_ok=True)
        key_bin_path = os.path.join(drm_dir, "drm.key")
        keyinfo_path = os.path.join(drm_dir, "drm.keyinfo")
        with open(key_bin_path, "wb") as kf:
            kf.write(bytes.fromhex(key_hex))
        with open(keyinfo_path, "w", encoding="utf-8") as kif:
            kif.write(f"drm.key\n{key_bin_path}\n")
        return keyinfo_path

    @classmethod
    def _calc_bitrate_for_resolution(cls, w: int, h: int, src_bitrate: Optional[int] = None) -> tuple:
        max_dim = max(int(w or 0), int(h or 0))
        if h >= 2160 or w >= 3840:
            vb, mr, bs = 10000, 12000, 20000
        elif h >= 1440 or w >= 2560:
            vb, mr, bs = 7000, 8500, 14000
        elif h >= 1080 or w >= 1920:
            vb, mr, bs = 4800, 5600, 9600
        elif h >= 900 or w >= 1600:
            vb, mr, bs = 3800, 4400, 7600
        elif h >= 720 or max_dim >= 1280:
            vb, mr, bs = 2500, 2900, 5000
        elif h >= 576:
            vb, mr, bs = 1600, 1900, 3200
        elif h >= 480:
            vb, mr, bs = 1200, 1400, 2400
        else:
            vb, mr, bs = 750, 900, 1500
        if src_bitrate and src_bitrate > 0:
            src_kbps = int(src_bitrate // 1000)
            if src_kbps > vb and src_kbps <= 16000:
                vb = src_kbps
                mr = int(vb * 1.15)
                bs = int(vb * 2)
        return (f"{vb}k", f"{mr}k", f"{bs}k")

    @classmethod
    def _parse_hls_master_playlist(cls, text: str, base_url: str = "", policy: str = "highest") -> dict:
        """Parse an HLS master playlist (#EXT-X-STREAM-INF) and choose variant matching policy."""
        if not text or "#EXT-X-STREAM-INF" not in text:
            return {"is_master": False, "chosen_uri": None, "variants": []}

        lines = [ln.strip() for ln in text.splitlines() if ln.strip()]
        audio_group_uris = set()
        for ln in lines:
            if ln.startswith("#EXT-X-MEDIA:") and "TYPE=AUDIO" in ln and 'URI="' in ln:
                gm = re.search(r'GROUP-ID="([^"]+)"', ln)
                um = re.search(r'URI="([^"]+)"', ln)
                if gm and um and um.group(1).strip():
                    audio_group_uris.add(gm.group(1).strip())

        variants = []
        i = 0
        while i < len(lines):
            ln = lines[i]
            if ln.startswith("#EXT-X-STREAM-INF:"):
                attrs = ln[len("#EXT-X-STREAM-INF:"):]
                w, h = 0, 0
                rm = re.search(r'RESOLUTION=(\d+)x(\d+)', attrs)
                if rm:
                    w, h = int(rm.group(1)), int(rm.group(2))
                bm = re.search(r'(?:^|,)BANDWIDTH=(\d+)', attrs)
                abm = re.search(r'(?:^|,)AVERAGE-BANDWIDTH=(\d+)', attrs)
                bw = int(bm.group(1)) if bm else (int(abm.group(1)) if abm else 0)
                am = re.search(r'AUDIO="([^"]+)"', attrs)
                audio_grp = am.group(1).strip() if am else ""
                uri = ""
                j = i + 1
                while j < len(lines):
                    if not lines[j].startswith("#"):
                        uri = lines[j]
                        break
                    j += 1
                if uri:
                    full_uri = urllib.parse.urljoin(base_url, uri) if base_url else uri
                    variants.append({
                        "uri": full_uri,
                        "width": w,
                        "height": h,
                        "pixels": w * h,
                        "bandwidth": bw,
                        "audio_group": audio_grp,
                    })
                i = j + 1
            else:
                i += 1

        if not variants:
            return {"is_master": True, "chosen_uri": None, "variants": []}

        pol = (policy or "highest").strip().lower()
        if pol == "first":
            chosen = variants[0]
        elif pol == "lowest":
            chosen = min(variants, key=lambda v: (v["pixels"] if v["pixels"] > 0 else 10**12, v["bandwidth"] if v["bandwidth"] > 0 else 10**12))
        elif pol in ("1080", "720", "480"):
            target_h = int(pol)
            chosen = max(
                variants,
                key=lambda v: (
                    1 if v["height"] == target_h else 0,
                    -(abs(v["height"] - target_h)) if v["height"] > 0 else -99999,
                    1 if v["height"] >= target_h else 0,
                    v["pixels"],
                    v["bandwidth"],
                ),
            )
        else:
            chosen = max(variants, key=lambda v: (v["pixels"], v["bandwidth"]))

        has_sep_audio = bool(chosen["audio_group"] and chosen["audio_group"] in audio_group_uris)
        return {
            "is_master": True,
            "chosen_uri": chosen["uri"],
            "width": chosen["width"],
            "height": chosen["height"],
            "bandwidth": chosen["bandwidth"],
            "has_separate_audio": has_sep_audio,
            "variants": variants,
        }

    @classmethod
    def _resolve_http_hls_variant(cls, source_url: str, headers_dict: dict, source_format: str = "auto", policy: str = "highest") -> dict:
        """Safely peek HTTP HLS master playlists and unwrap muxed highest/matching variant URL."""
        pol = (policy or "highest").strip().lower()
        if pol == "first" or not (source_url.startswith("http://") or source_url.startswith("https://")):
            return {"url": source_url, "is_hls": False, "has_separate_audio": False}
        parsed_path = (urllib.parse.urlparse(source_url).path or "").lower()
        if source_format in ("mpegts", "dash", "flv", "mp4", "rtsp", "rtmp"):
            return {"url": source_url, "is_hls": False, "has_separate_audio": False}
        if source_format == "auto" and parsed_path.endswith((".ts", ".mp4", ".flv", ".mkv", ".mpd")):
            return {"url": source_url, "is_hls": source_format == "hls", "has_separate_audio": False}

        cur_url = source_url
        best_meta = {"url": source_url, "is_hls": source_format == "hls", "has_separate_audio": False, "width": 0, "height": 0, "bandwidth": 0, "variants": []}
        try:
            with httpx.Client(verify=False, follow_redirects=True, timeout=3.5) as hc:
                for _ in range(2):
                    with hc.stream("GET", cur_url, headers=headers_dict) as resp:
                        if resp.status_code >= 400:
                            break
                        ctype = (resp.headers.get("content-type") or "").lower()
                        if any(bt in ctype for bt in ("video/mp2t", "video/mp4", "video/x-flv", "application/dash+xml")):
                            break
                        chunks = []
                        total = 0
                        is_m3u = False
                        for chunk in resp.iter_bytes(chunk_size=8192):
                            if not chunk:
                                continue
                            if not chunks:
                                head = chunk[:64].lstrip(b"\xef\xbb\xbf \t\r\n")
                                if not head.startswith(b"#EXTM3U"):
                                    break
                                is_m3u = True
                            chunks.append(chunk)
                            total += len(chunk)
                            if total >= 524288:
                                break
                        if not is_m3u:
                            break
                        best_meta["is_hls"] = True
                        text = b"".join(chunks).decode("utf-8", errors="ignore")
                        parsed = cls._parse_hls_master_playlist(text, str(resp.url), policy=pol)
                        if not parsed.get("is_master") or not parsed.get("chosen_uri"):
                            break
                        best_meta["variants"] = parsed.get("variants", [])
                        if parsed.get("width"):
                            best_meta["width"] = parsed["width"]
                        if parsed.get("height"):
                            best_meta["height"] = parsed["height"]
                        if parsed.get("bandwidth"):
                            best_meta["bandwidth"] = parsed["bandwidth"]
                        if parsed.get("has_separate_audio"):
                            best_meta["url"] = str(resp.url)
                            best_meta["has_separate_audio"] = True
                            break
                        nxt_url = parsed["chosen_uri"]
                        if not is_safe_stream_source_url(nxt_url) or nxt_url == cur_url:
                            break
                        cur_url = nxt_url
                        best_meta["url"] = cur_url
        except Exception:
            pass
        return best_meta

    @classmethod
    def _build_input_demux_args(
        cls,
        source: str,
        source_format: str = "auto",
        drm_clearkey: str = "",
        user_agent: str = "VLC/3.0.18 LibVLC/3.0.18",
        referer: str = "",
        headers_str: str = "",
        for_probe: bool = False,
        detected_hls: bool = False,
    ) -> List[str]:
        is_rtmp_input = source.startswith("rtmp://") or source.startswith("rtmps://") or source_format == "rtmp"
        is_rtsp_input = source.startswith("rtsp://") or source_format == "rtsp"
        is_listen_input = "listen=1" in source or source.startswith("listen://")
        is_http_input = source.startswith("http://") or source.startswith("https://")
        is_mpd = (source_format == "dash") or (source_format == "auto" and ((".mpd" in source.lower()) or ("dash" in source.lower())))

        fmt_map = {
            "hls": ["-f", "hls"],
            "mpegts": ["-f", "mpegts"],
            "dash": ["-f", "dash"],
            "flv": ["-f", "flv"],
            "mp4": ["-f", "mov,mp4,m4a,3gp,3g2,mj2"],
        }
        explicit_fmt_opts = fmt_map.get(source_format, [])

        cenc_opts = []
        norm_drm = cls._normalize_clearkey(drm_clearkey)
        if norm_drm:
            if "," in norm_drm and FFMPEG_HAS_CENC_KEYS:
                # Multiple KID:KEY pairs -> convert to KID=KEY,KID2=KEY2 if supported
                pairs = [p.replace(":", "=", 1) for p in norm_drm.split(",") if ":" in p]
                cenc_opts += ["-cenc_decryption_keys", ",".join(pairs) if pairs else norm_drm]
            else:
                # Single KID:KEY or raw KEY -> standard FFmpeg dash demuxer uses -cenc_decryption_key <KEY>
                first_pair = norm_drm.split(",")[0]
                key_only = first_pair.split(":")[-1].strip()
                if key_only:
                    if FFMPEG_HAS_CENC_KEY or is_mpd:
                        cenc_opts += ["-cenc_decryption_key", key_only]
                    else:
                        cenc_opts += ["-decryption_key", key_only]

        analyze_us = "5000000" if for_probe else "15000000"
        probe_sz = "5000000" if for_probe else "15000000"
        net_timeout = "4000000" if for_probe else "30000000"

        if is_listen_input and not for_probe:
            listen_target = source.replace("listen://", "rtmp://0.0.0.0:")
            listen_target = re.sub(r"\?listen=1", "", listen_target)
            return ["-listen", "1", "-f", "flv"] + cenc_opts + ["-i", listen_target]
        if is_rtsp_input:
            args = [
                "-rtsp_transport", "tcp",
                "-user_agent", user_agent,
                "-analyzeduration", analyze_us,
                "-probesize", probe_sz,
            ]
            if not for_probe:
                args += ["-avoid_negative_ts", "make_zero", "-fflags", "+genpts+discardcorrupt"]
            return args + cenc_opts + ["-i", source]
        if is_http_input:
            is_hls = detected_hls or (source_format == "hls") or (source_format == "auto" and ((".m3u8" in source.lower()) or ("/hls" in source.lower()) or ("m3u" in source.lower())))
            http_opts = [
                "-user_agent", user_agent,
                "-headers", headers_str or f"User-Agent: {user_agent}\r\nAccept: */*\r\n",
            ]
            if referer:
                http_opts += ["-referer", referer]
            http_opts += ["-timeout", net_timeout]
            if not for_probe:
                http_opts += [
                    "-reconnect", "1",
                    "-reconnect_on_network_error", "1",
                    "-reconnect_on_http_error", "4xx,5xx",
                    "-reconnect_delay_max", "5",
                ]
                if not is_hls and not is_mpd:
                    http_opts += ["-reconnect_streamed", "1", "-reconnect_at_eof", "1"]
            http_opts += ["-analyzeduration", analyze_us, "-probesize", probe_sz]
            if is_mpd or norm_drm:
                http_opts += ["-allowed_extensions", "ALL"]
            elif is_hls:
                http_opts += ["-allowed_extensions", "ALL"]
                if FFMPEG_HAS_EXTENSION_PICKY:
                    http_opts += ["-extension_picky", "0"]
            http_opts += explicit_fmt_opts + cenc_opts
            if not for_probe:
                http_opts += ["-avoid_negative_ts", "make_zero", "-fflags", "+genpts+discardcorrupt"]
            return http_opts + ["-i", source]
        if is_rtmp_input:
            args = ["-f", "flv", "-analyzeduration", analyze_us, "-probesize", probe_sz]
            if not for_probe:
                args += ["-avoid_negative_ts", "make_zero", "-fflags", "+genpts+discardcorrupt"]
            return args + cenc_opts + ["-i", source]
        args = list(explicit_fmt_opts) + ["-analyzeduration", analyze_us, "-probesize", probe_sz]
        if not for_probe:
            args += ["-avoid_negative_ts", "make_zero", "-fflags", "+genpts+discardcorrupt"]
        return args + cenc_opts + ["-i", source]

    @classmethod
    def _select_streams_for_policy(cls, video_streams: list, audio_streams: list, programs: list, policy: str = "highest") -> dict:
        v_candidates = [s for s in (video_streams or []) if not (s.get("disposition") or {}).get("attached_pic")]
        if not v_candidates:
            v_candidates = list(video_streams or [])

        prog_by_stream = {}
        prog_audio_by_pid = {}
        for pr in (programs or []):
            pid = pr.get("program_id")
            p_tags = pr.get("tags") or {}
            p_vbr = 0
            try:
                p_vbr = int(p_tags.get("variant_bitrate") or 0)
            except Exception:
                p_vbr = 0
            a_idxs = []
            for ps in (pr.get("streams") or []):
                s_idx = ps.get("index")
                if s_idx is not None:
                    prog_by_stream[s_idx] = (pid, p_vbr)
                    if ps.get("codec_type") == "audio":
                        a_idxs.append(s_idx)
            if pid is not None:
                prog_audio_by_pid[pid] = a_idxs

        def _v_metrics(vs):
            idx = vs.get("index")
            w = int(vs.get("width") or 0)
            h = int(vs.get("height") or 0)
            tags = vs.get("tags") or {}
            br = 0
            for raw_br in (vs.get("bit_rate"), tags.get("variant_bitrate"), (prog_by_stream.get(idx) or (None, 0))[1]):
                if raw_br:
                    try:
                        val = int(float(raw_br))
                        if val > 0:
                            br = val
                            break
                    except Exception:
                        pass
            return idx, w, h, w * h, br

        best_v = None
        pol = (policy or "highest").strip().lower()
        if v_candidates:
            if pol == "first":
                best_v = v_candidates[0]
            elif pol == "lowest":
                best_v = min(v_candidates, key=lambda s: (lambda _i, _w, _h, px, br: (px if px > 0 else 10**12, br if br > 0 else 10**12))(*_v_metrics(s)))
            elif pol in ("1080", "720", "480"):
                target_h = int(pol)
                best_v = max(
                    v_candidates,
                    key=lambda s: (lambda _i, _w, h, px, br: (
                        1 if h == target_h else 0,
                        -(abs(h - target_h)) if h > 0 else -99999,
                        1 if h >= target_h else 0,
                        px,
                        br,
                    ))(*_v_metrics(s)),
                )
            else:
                best_v = max(v_candidates, key=lambda s: (lambda _i, _w, _h, px, br: (px, br))(*_v_metrics(s)))

        best_v_idx, src_w, src_h, _, src_bitrate = _v_metrics(best_v) if best_v else (None, 0, 0, 0, 0)

        best_a_idx = None
        if best_v_idx is not None and best_v_idx in prog_by_stream:
            pid = prog_by_stream[best_v_idx][0]
            prog_as = prog_audio_by_pid.get(pid) or []
            if prog_as:
                best_a_idx = prog_as[0]
        if best_a_idx is None and audio_streams:
            best_a_idx = audio_streams[0].get("index")

        return {
            "best_v_idx": best_v_idx,
            "best_a_idx": best_a_idx,
            "src_w": src_w if src_w >= 128 else None,
            "src_h": src_h if src_h >= 96 else None,
            "src_bitrate": src_bitrate if src_bitrate > 0 else None,
            "has_audio": len(audio_streams or []) > 0,
            "video_streams": [
                {
                    "index": _v_metrics(s)[0],
                    "width": _v_metrics(s)[1],
                    "height": _v_metrics(s)[2],
                    "bitrate": _v_metrics(s)[4],
                    "codec": s.get("codec_name", ""),
                }
                for s in v_candidates
            ],
        }

    @classmethod
    def probe_source_stream(
        cls,
        source_url: str,
        source_format: str = "auto",
        drm_clearkey: str = "",
        user_agent: str = "",
        referer: str = "",
        headers_str: str = "",
        policy: str = "highest",
        detected_hls: bool = False,
        force_refresh: bool = False,
    ) -> dict:
        """Inspect source video/audio tracks via FFprobe (with FFmpeg fallback) and pick matching streams."""
        empty_res = {
            "best_v_idx": None,
            "best_a_idx": None,
            "src_w": None,
            "src_h": None,
            "src_bitrate": None,
            "has_audio": True,
            "video_streams": [],
            "audio_count": 1,
        }
        if not is_safe_stream_source_url(source_url) or "listen=1" in source_url or source_url.startswith("listen://"):
            return empty_res

        ua = sanitize_http_header_value(user_agent) or "VLC/3.0.18 LibVLC/3.0.18"
        ref = sanitize_http_header_value(referer)
        cache_key = f"{source_url}|{source_format}|{drm_clearkey}|{ua}|{ref}|{headers_str}|{detected_hls}"
        now = time.time()
        cached_raw = None
        if not force_refresh:
            with cls._lock:
                entry = cls._probe_cache.get(cache_key)
                if entry and (now - entry[0]) < 15.0:
                    cached_raw = entry[1]

        if cached_raw is None:
            video_streams = []
            audio_streams = []
            programs = []
            has_audio_flag = True
            probe_succeeded = False

            demux_args = cls._build_input_demux_args(
                source_url,
                source_format=source_format,
                drm_clearkey=drm_clearkey,
                user_agent=ua,
                referer=ref,
                headers_str=headers_str,
                for_probe=True,
                detected_hls=detected_hls,
            )

            try:
                fp_cmd = [FFPROBE_PATH, "-v", "quiet", "-print_format", "json", "-show_streams", "-show_programs"] + demux_args
                fp_res = subprocess.run(fp_cmd, capture_output=True, text=True, timeout=6.0)
                if fp_res.returncode == 0 and fp_res.stdout and fp_res.stdout.strip().startswith("{"):
                    parsed = json.loads(fp_res.stdout)
                    all_streams = parsed.get("streams") or []
                    video_streams = [s for s in all_streams if s.get("codec_type") == "video"]
                    audio_streams = [s for s in all_streams if s.get("codec_type") == "audio"]
                    programs = parsed.get("programs") or []
                    if all_streams:
                        probe_succeeded = True
                        has_audio_flag = len(audio_streams) > 0
            except Exception:
                pass

            if not probe_succeeded:
                try:
                    ff_cmd = [FFMPEG_PATH, "-hide_banner"] + demux_args + ["-t", "0.3", "-f", "null", "-"]
                    ff_res = subprocess.run(ff_cmd, capture_output=True, text=True, timeout=6.5)
                    stderr_t = ff_res.stderr or ""
                    stderr_l = stderr_t.lower()
                    for m in re.finditer(r"Stream #0:(\d+)[^:]*:\s*Video:\s*([^,\s]+).*?,\s*(\d{2,5})x(\d{2,5})", stderr_t):
                        video_streams.append({
                            "index": int(m.group(1)),
                            "codec_name": m.group(2),
                            "codec_type": "video",
                            "width": int(m.group(3)),
                            "height": int(m.group(4)),
                        })
                    for am in re.finditer(r"Stream #0:(\d+)[^:]*:\s*Audio:", stderr_t):
                        audio_streams.append({"index": int(am.group(1)), "codec_type": "audio"})
                    if audio_streams:
                        has_audio_flag = True
                    elif "output #0, null" in stderr_l and "audio:" not in stderr_l:
                        has_audio_flag = False
                except Exception:
                    pass

            cached_raw = {
                "video_streams": video_streams,
                "audio_streams": audio_streams,
                "programs": programs,
                "has_audio_flag": has_audio_flag,
            }
            with cls._lock:
                if len(cls._probe_cache) > 128:
                    cls._probe_cache.clear()
                cls._probe_cache[cache_key] = (now, cached_raw)

        selected = cls._select_streams_for_policy(
            cached_raw["video_streams"],
            cached_raw["audio_streams"],
            cached_raw["programs"],
            policy=policy,
        )
        selected["has_audio"] = cached_raw["has_audio_flag"] if not cached_raw["audio_streams"] else True
        selected["audio_count"] = len(cached_raw["audio_streams"])
        return selected

    @classmethod
    def check_has_audio(cls, source_url: str, drm_clearkey: str = "", user_agent: str = "", headers_str: str = "") -> bool:
        """Fast robust check whether the source stream contains at least one audio track."""
        res = cls.probe_source_stream(
            source_url,
            drm_clearkey=drm_clearkey,
            user_agent=user_agent,
            headers_str=headers_str,
        )
        return bool(res.get("has_audio", True))

    @classmethod
    def build_ffmpeg_cmd(cls, channel: dict, out_dir: str, local_logo: Optional[str] = None, local_text: Optional[str] = None) -> List[str]:
        source = channel["source_url"].strip()
        if not is_safe_stream_source_url(source):
            raise ValueError("Unsupported or unsafe source stream URL scheme")

        mode = channel.get("transcode_mode", "copy").strip().lower()
        logo_mode = channel.get("logo_mode", "none").strip()
        rtmp_push = channel.get("rtmp_push_url", "").strip()
        if rtmp_push and not is_safe_stream_source_url(rtmp_push):
            rtmp_push = ""
        drm_clearkey = cls._normalize_clearkey(channel.get("drm_clearkey", ""))
        source_format = str(channel.get("source_format", "auto") or "auto").strip().lower()
        source_quality_policy = str(channel.get("source_quality_policy", "highest") or "highest").strip().lower()
        buffer_duration = max(3, min(600, int(channel.get("buffer_duration", 30))))
        ultra_buffer = bool(channel.get("ultra_buffer", 0)) or buffer_duration >= 60

        # HTTP Headers & Protection options (Default to VLC/3.0.18 to prevent anti-restream/bot redirects)
        user_agent = sanitize_http_header_value(channel.get("http_user_agent", "")) or "VLC/3.0.18 LibVLC/3.0.18"
        referer = sanitize_http_header_value(channel.get("http_referer", ""))
        origin = sanitize_http_header_value(channel.get("http_origin", ""))
        cookie = sanitize_http_header_value(channel.get("http_cookie", ""))
        custom_headers = channel.get("custom_headers", [])

        headers_list = [f"User-Agent: {user_agent}", "Accept: */*"]
        headers_dict = {"User-Agent": user_agent, "Accept": "*/*"}
        if referer:
            headers_list.append(f"Referer: {referer}")
            headers_dict["Referer"] = referer
        if origin:
            headers_list.append(f"Origin: {origin}")
            headers_dict["Origin"] = origin
        if cookie:
            headers_list.append(f"Cookie: {cookie}")
            headers_dict["Cookie"] = cookie
        if isinstance(custom_headers, list):
            for h in custom_headers:
                if isinstance(h, dict):
                    k = sanitize_http_header_value(h.get("key", "")).replace(":", "")
                    v = sanitize_http_header_value(h.get("value", ""))
                    if k and v:
                        headers_list.append(f"{k}: {v}")
                        headers_dict[k] = v

        headers_str = "\r\n".join(headers_list) + "\r\n"

        # Dimensions & Aspect Ratio Configuration
        custom_width = channel.get("custom_width")
        custom_height = channel.get("custom_height")
        aspect_ratio_mode = str(channel.get("aspect_ratio_mode", "pad")).strip().lower()

        is_source_preserving_mode = mode in ("copy", "original")
        profile = QUALITY_PROFILES.get(mode, QUALITY_PROFILES.get("smart", QUALITY_PROFILES["720p"]))
        w = profile.get("width") or (1920 if is_source_preserving_mode else 1280)
        h = profile.get("height") or (1080 if is_source_preserving_mode else 720)

        has_custom_dim = False
        try:
            if custom_width and int(custom_width) > 0:
                cw = int(custom_width)
                w = max(128, cw - (cw % 2))
                has_custom_dim = True
        except Exception:
            pass
        try:
            if custom_height and int(custom_height) > 0:
                ch = int(custom_height)
                h = max(96, ch - (ch % 2))
                has_custom_dim = True
        except Exception:
            pass

        # Audio Codec configuration
        audio_codec_key = channel.get("audio_codec", "aac").strip().lower()
        if audio_codec_key not in AUDIO_CODECS:
            audio_codec_key = "aac"
        ac_cfg = AUDIO_CODECS[audio_codec_key]

        hls_index = os.path.join(out_dir, "index.m3u8")
        seg_pattern = os.path.join(out_dir, "seg_%05d.ts")

        cmd = [
            FFMPEG_PATH,
            "-hide_banner",
            "-loglevel", "warning",
            "-nostats",
            "-protocol_whitelist", "file,http,https,tcp,tls,crypto,data,rtmp,rtmps,rtsp,udp,srt",
        ]

        # Visual filters detection (determined before probe so filter+copy knows it needs source resolution)
        enable_delogo = bool(channel.get("enable_delogo", 0))
        delogo_x = int(channel.get("delogo_x", 2))
        delogo_y = int(channel.get("delogo_y", 2))
        delogo_w = max(10, int(channel.get("delogo_w", 140)))
        delogo_h = max(10, int(channel.get("delogo_h", 60)))

        enable_blur = bool(channel.get("enable_blur", 0))
        blur_x = int(channel.get("blur_x", 0))
        blur_y = int(channel.get("blur_y", 0))
        blur_w = max(10, int(channel.get("blur_w", 120)))
        blur_h = max(10, int(channel.get("blur_h", 60)))
        blur_power = max(1, min(50, int(channel.get("blur_power", 10))))

        color_enhancement = channel.get("color_enhancement", "none").strip()
        has_color_fx = bool(color_enhancement in COLOR_ENHANCEMENTS and COLOR_ENHANCEMENTS[color_enhancement]["filter"])

        has_logo = bool(local_logo and os.path.exists(local_logo) and logo_mode != "none")
        overlay_text = channel.get("overlay_text", "").strip()
        has_text = bool(local_text and os.path.exists(local_text) and overlay_text)

        ticker_enabled = bool(channel.get("ticker_enabled", 0))
        ticker_text = channel.get("ticker_text", "").strip()
        has_ticker = bool(ticker_enabled and ticker_text)
        local_ticker = None
        if has_ticker:
            local_ticker = cls.prepare_text(channel.get("slug", "channel"), ticker_text, suffix="ticker")
            if not local_ticker or not os.path.exists(local_ticker):
                has_ticker = False

        has_visual_filters = (
            enable_delogo or enable_blur or has_color_fx or
            has_logo or has_text or has_ticker or has_custom_dim or (aspect_ratio_mode and aspect_ratio_mode != "pad")
        )

        # Resolve master HLS playlist variant directly when safe, and probe multi-variant/filtered sources
        hls_res = cls._resolve_http_hls_variant(source, headers_dict, source_format=source_format, policy=source_quality_policy)
        source = hls_res.get("url") or source
        detected_hls = bool(hls_res.get("is_hls"))
        has_separate_audio = bool(hls_res.get("has_separate_audio"))

        is_listen_input = "listen=1" in source or source.startswith("listen://")
        is_mpd = (source_format == "dash") or (source_format == "auto" and ((".mpd" in source.lower()) or ("dash" in source.lower())))
        is_hls = detected_hls or (source_format == "hls") or (source_format == "auto" and ((".m3u8" in source.lower()) or ("/hls" in source.lower()) or ("m3u" in source.lower())))
        needs_probe = (not is_listen_input) and (
            mode == "multi"
            or (is_source_preserving_mode and (has_visual_filters or mode == "original") and not has_custom_dim)
            or has_separate_audio
            or is_mpd
            or (source_quality_policy != "first" and (is_hls or source_format in ("hls", "dash", "mpegts")))
        )

        probe_info = {}
        if needs_probe:
            probe_info = cls.probe_source_stream(
                source,
                source_format=source_format,
                drm_clearkey=drm_clearkey,
                user_agent=user_agent,
                referer=referer,
                headers_str=headers_str,
                policy=source_quality_policy,
                detected_hls=detected_hls,
            )

        best_v_idx = probe_info.get("best_v_idx")
        best_a_idx = probe_info.get("best_a_idx")
        src_w = probe_info.get("src_w") or (hls_res.get("width") if hls_res.get("width") and hls_res.get("width") >= 128 else None)
        src_h = probe_info.get("src_h") or (hls_res.get("height") if hls_res.get("height") and hls_res.get("height") >= 96 else None)
        src_bitrate = probe_info.get("src_bitrate") or (hls_res.get("bandwidth") if hls_res.get("bandwidth") else None)

        keep_native_dims = False
        if is_source_preserving_mode and not has_custom_dim:
            if src_w and src_h:
                w = src_w - (src_w % 2)
                h = src_h - (src_h % 2)
            if aspect_ratio_mode == "pad":
                keep_native_dims = True

        v_map = f"0:{best_v_idx}" if best_v_idx is not None else "0:v:0?"
        a_map = f"0:{best_a_idx}?" if best_a_idx is not None else "0:a?"
        v_filter_in = f"0:{best_v_idx}" if best_v_idx is not None else "0:v"

        cmd += cls._build_input_demux_args(
            source,
            source_format=source_format,
            drm_clearkey=drm_clearkey,
            user_agent=user_agent,
            referer=referer,
            headers_str=headers_str,
            for_probe=False,
            detected_hls=detected_hls,
        )

        # Voice Effect configuration
        voice_effect = channel.get("voice_effect", "none").strip()
        ve_cfg = VOICE_EFFECTS.get(voice_effect, VOICE_EFFECTS["none"])
        has_voice_fx = bool(ve_cfg.get("filter"))

        # Ultra-Buffer and sliding window configuration
        hls_seg_duration = 6 if ultra_buffer else 4
        calculated_list_size = max(10, (buffer_duration // hls_seg_duration) + 4)
        hls_time = str(hls_seg_duration)
        hls_list_size = str(calculated_list_size)
        queue_opts = ["-max_muxing_queue_size", "8192"]
        hls_flags_str = "delete_segments+omit_endlist+temp_file+independent_segments"

        font_file = cls.get_font_file() if (has_text or has_ticker) else ""
        font_opt = f":fontfile='{escape_ffmpeg_filter_path(font_file)}'" if font_file else ""
        shaping_opt = ":text_shaping=1" if FFMPEG_HAS_DRAWTEXT_SHAPING else ""

        # Audio arguments builder helper
        def get_audio_args(stream_idx: Optional[int] = None) -> List[str]:
            codec_tag = f"-c:a:{stream_idx}" if stream_idx is not None else "-c:a"
            bitrate_tag = f"-b:a:{stream_idx}" if stream_idx is not None else "-b:a"
            ar_tag = f"-ar:{stream_idx}" if stream_idx is not None else "-ar"
            af_tag = f"-af:{stream_idx}" if stream_idx is not None else "-af"

            res = []
            if has_voice_fx:
                res += [af_tag, ve_cfg["filter"]]
                used_codec = ac_cfg["codec"] if ac_cfg["codec"] != "copy" else "aac"
                res += [codec_tag, used_codec]
                res += [bitrate_tag, ac_cfg.get("bitrate") or "128k"]
                res += [ar_tag, ac_cfg.get("rate") or "44100"]
                return res

            if ac_cfg["codec"] == "copy":
                return [codec_tag, "copy"]

            res += [codec_tag, ac_cfg["codec"]]
            if ac_cfg.get("bitrate"):
                res += [bitrate_tag, ac_cfg["bitrate"]]
            if ac_cfg.get("rate"):
                res += [ar_tag, ac_cfg["rate"]]
            return res

        # Append logo input if present
        if has_logo:
            ext = os.path.splitext(local_logo)[1].lower()
            if ext == ".gif":
                cmd += ["-ignore_loop", "0", "-i", local_logo]
            elif ext in [".mp4", ".webm", ".mkv", ".mov", ".avi"]:
                cmd += ["-stream_loop", "-1", "-i", local_logo]
            else:
                cmd += ["-i", local_logo]

        # Aspect Ratio & Scaling Filter Generator
        def get_scale_filter(target_w: int, target_h: int) -> str:
            if aspect_ratio_mode == "stretch":
                return f"scale={target_w}:{target_h}:flags=bicubic,setsar=1,format=yuv420p"
            elif aspect_ratio_mode == "crop":
                return f"scale={target_w}:{target_h}:force_original_aspect_ratio=increase:flags=bicubic,crop={target_w}:{target_h}:(in_w-{target_w})/2:(in_h-{target_h})/2,setsar=1,format=yuv420p"
            elif aspect_ratio_mode == "16_9":
                return f"setdar=16/9,scale={target_w}:{target_h}:force_original_aspect_ratio=decrease:flags=bicubic,pad={target_w}:{target_h}:'trunc((ow-iw)/4)*2':'trunc((oh-ih)/4)*2':color=black,setsar=1,format=yuv420p"
            elif aspect_ratio_mode == "9_16":
                return f"setdar=9/16,scale={target_w}:{target_h}:force_original_aspect_ratio=decrease:flags=bicubic,pad={target_w}:{target_h}:'trunc((ow-iw)/4)*2':'trunc((oh-ih)/4)*2':color=black,setsar=1,format=yuv420p"
            elif aspect_ratio_mode == "4_3":
                return f"setdar=4/3,scale={target_w}:{target_h}:force_original_aspect_ratio=decrease:flags=bicubic,pad={target_w}:{target_h}:'trunc((ow-iw)/4)*2':'trunc((oh-ih)/4)*2':color=black,setsar=1,format=yuv420p"
            else:  # pad
                return f"scale={target_w}:{target_h}:force_original_aspect_ratio=decrease:flags=bicubic,pad={target_w}:{target_h}:'trunc((ow-iw)/4)*2':'trunc((oh-ih)/4)*2':color=black,setsar=1,format=yuv420p"

        # Unified Filter Graph Generator (Scale-First + Safe Inpainting/Delogo)
        def build_canvas_filter_graph(canvas_w: int, canvas_h: int, in_label: str = "0:v", out_label: str = "vout", skip_scale: bool = False) -> str:
            v_filters = []
            cur_tag = in_label
            nxt_idx = 1

            # 1. Scale and conform aspect ratio first (skipped when preserving exact native pixels)
            nxt_tag = f"v_scaled_{nxt_idx}"
            nxt_idx += 1
            if skip_scale:
                v_filters.append(f"[{cur_tag}]setsar=1,format=yuv420p[{nxt_tag}]")
            else:
                scale_cmd = get_scale_filter(canvas_w, canvas_h)
                v_filters.append(f"[{cur_tag}]{scale_cmd}[{nxt_tag}]")
            cur_tag = nxt_tag

            # 2. Delogo / Smart Inpainting (with safe margins to never crash FFmpeg)
            if enable_delogo:
                delogo_w_val = max(10, min(delogo_w, canvas_w - 8))
                delogo_h_val = max(10, min(delogo_h, canvas_h - 8))
                safe_dx = max(2, min(delogo_x, canvas_w - delogo_w_val - 2))
                safe_dy = max(2, min(delogo_y, canvas_h - delogo_h_val - 2))
                nxt_tag = f"v_delogo_{nxt_idx}"
                nxt_idx += 1
                v_filters.append(f"[{cur_tag}]delogo=x={safe_dx}:y={safe_dy}:w={delogo_w_val}:h={delogo_h_val}:show=0[{nxt_tag}]")
                cur_tag = nxt_tag

            # 3. Blur Box
            if enable_blur:
                blur_w_val = max(10, min(blur_w, canvas_w - 4))
                blur_h_val = max(10, min(blur_h, canvas_h - 4))
                safe_bx = max(0, min(blur_x, canvas_w - blur_w_val))
                safe_by = max(0, min(blur_y, canvas_h - blur_h_val))
                nxt_tag = f"v_blur_{nxt_idx}"
                nxt_idx += 1
                v_filters.append(
                    f"[{cur_tag}]split[v_pblur_{nxt_idx}][v_crop_{nxt_idx}];"
                    f"[v_crop_{nxt_idx}]crop={blur_w_val}:{blur_h_val}:{safe_bx}:{safe_by},boxblur={blur_power}:2[v_bpart_{nxt_idx}];"
                    f"[v_pblur_{nxt_idx}][v_bpart_{nxt_idx}]overlay={safe_bx}:{safe_by}[{nxt_tag}]"
                )
                cur_tag = nxt_tag

            # 4. Color Enhancement
            if has_color_fx:
                nxt_tag = f"v_color_{nxt_idx}"
                nxt_idx += 1
                ce_filter = COLOR_ENHANCEMENTS[color_enhancement]["filter"]
                v_filters.append(f"[{cur_tag}]{ce_filter}[{nxt_tag}]")
                cur_tag = nxt_tag

            # 5. Logo / Watermark
            if has_logo:
                nxt_tag = f"v_logo_{nxt_idx}"
                nxt_idx += 1
                logo_x_pos = channel.get("logo_x")
                logo_y_pos = channel.get("logo_y")
                logo_w_pos = channel.get("logo_w")
                logo_h_pos = channel.get("logo_h")
                ext = os.path.splitext(local_logo)[1].lower()
                is_anim = ext in [".gif", ".mp4", ".webm", ".mkv", ".mov", ".avi"]
                pts_fix = "[1:v]setpts=PTS-STARTPTS," if is_anim else "[1:v]"

                if logo_mode == "custom" and logo_x_pos is not None and logo_y_pos is not None:
                    safe_lx = max(0, min(int(logo_x_pos), canvas_w - 16))
                    safe_ly = max(0, min(int(logo_y_pos), canvas_h - 16))
                    if logo_w_pos and logo_h_pos and int(logo_w_pos) > 0 and int(logo_h_pos) > 0:
                        lw = max(16, min(canvas_w, int(logo_w_pos) - (int(logo_w_pos) % 2)))
                        lh = max(16, min(canvas_h, int(logo_h_pos) - (int(logo_h_pos) % 2)))
                        logo_scale_expr = f"scale={lw}:{lh}:force_original_aspect_ratio=decrease"
                    else:
                        logo_scale_expr = f"scale='min(iw,{int(canvas_w * 0.22)})':-2"
                    logo_scale = f"{pts_fix}{logo_scale_expr}[logo_{nxt_idx}];[{cur_tag}][logo_{nxt_idx}]overlay={safe_lx}:{safe_ly}:eof_action=repeat[{nxt_tag}]"
                elif logo_mode == "fullscreen":
                    logo_scale = f"{pts_fix}scale={canvas_w}:{canvas_h}[logo_{nxt_idx}];[{cur_tag}][logo_{nxt_idx}]overlay=0:0:eof_action=repeat[{nxt_tag}]"
                elif logo_mode == "center":
                    logo_scale = f"{pts_fix}scale='min(iw,{int(canvas_w * 0.5)})':-2[logo_{nxt_idx}];[{cur_tag}][logo_{nxt_idx}]overlay=(main_w-overlay_w)/2:(main_h-overlay_h)/2:eof_action=repeat[{nxt_tag}]"
                elif logo_mode == "top_left":
                    logo_scale = f"{pts_fix}scale='min(iw,{int(canvas_w * 0.22)})':-2[logo_{nxt_idx}];[{cur_tag}][logo_{nxt_idx}]overlay=25:25:eof_action=repeat[{nxt_tag}]"
                elif logo_mode == "bottom_right":
                    logo_scale = f"{pts_fix}scale='min(iw,{int(canvas_w * 0.22)})':-2[logo_{nxt_idx}];[{cur_tag}][logo_{nxt_idx}]overlay=main_w-overlay_w-25:main_h-overlay_h-25:eof_action=repeat[{nxt_tag}]"
                elif logo_mode == "bottom_left":
                    logo_scale = f"{pts_fix}scale='min(iw,{int(canvas_w * 0.22)})':-2[logo_{nxt_idx}];[{cur_tag}][logo_{nxt_idx}]overlay=25:main_h-overlay_h-25:eof_action=repeat[{nxt_tag}]"
                else:  # top_right
                    logo_scale = f"{pts_fix}scale='min(iw,{int(canvas_w * 0.22)})':-2[logo_{nxt_idx}];[{cur_tag}][logo_{nxt_idx}]overlay=main_w-overlay_w-25:25:eof_action=repeat[{nxt_tag}]"
                v_filters.append(logo_scale)
                cur_tag = nxt_tag

            # 6. Text Overlay
            if has_text:
                nxt_tag = f"v_text_{nxt_idx}"
                nxt_idx += 1
                text_pos = channel.get("text_position", "top_right").strip()
                text_color = sanitize_ffmpeg_color(channel.get("text_color", "white"), "white")
                text_size = max(12, min(120, int(channel.get("text_size", 26))))
                text_shadow = bool(channel.get("text_shadow", 0))
                shadow_color = sanitize_ffmpeg_color(channel.get("shadow_color", "black@0.8"), "black@0.8")
                shadow_x = max(-20, min(20, int(channel.get("shadow_x", 3))))
                shadow_y = max(-20, min(20, int(channel.get("shadow_y", 3))))

                shadow_str = f":shadowcolor={shadow_color}:shadowx={shadow_x}:shadowy={shadow_y}" if text_shadow else ""

                pos_map = {
                    "top_right": "x=w-tw-45:y=40",
                    "top_left": "x=45:y=40",
                    "bottom_right": "x=w-tw-45:y=h-th-40",
                    "bottom_left": "x=45:y=h-th-40",
                    "center": "x=(w-tw)/2:y=(h-th)/2",
                    "bottom_bar": "x=(w-tw)/2:y=h-th-25"
                }
                pos_expr = pos_map.get(text_pos, "x=w-tw-45:y=40")
                esc_text_path = escape_ffmpeg_filter_path(local_text)
                v_filters.append(
                    f"[{cur_tag}]drawtext=textfile='{esc_text_path}'{font_opt}{shaping_opt}:expansion=none:fontsize={text_size}:fontcolor={text_color}:box=1:boxcolor=black@0.65:boxborderw=8{shadow_str}:{pos_expr}[{nxt_tag}]"
                )
                cur_tag = nxt_tag

            # 7. Ticker
            if has_ticker:
                nxt_tag = f"v_ticker_{nxt_idx}"
                nxt_idx += 1
                t_speed = max(30, min(600, int(channel.get("ticker_speed", 120))))
                t_dir = channel.get("ticker_direction", "rtl").strip()
                t_pos = channel.get("ticker_position", "bottom").strip()
                t_size = max(14, min(96, int(channel.get("ticker_fontsize", 24))))
                t_color = sanitize_ffmpeg_color(channel.get("ticker_fontcolor", "yellow"), "yellow")
                t_box = sanitize_ffmpeg_color(channel.get("ticker_boxcolor", "black@0.75"), "black@0.75")

                t_y = "h-th-20" if t_pos == "bottom" else "20"
                if t_dir == "rtl":
                    t_x = f"w-mod(t*{t_speed}\\,w+text_w)"
                else:
                    t_x = f"-text_w+mod(t*{t_speed}\\,w+text_w)"

                esc_ticker_path = escape_ffmpeg_filter_path(local_ticker)
                v_filters.append(
                    f"[{cur_tag}]drawtext=textfile='{esc_ticker_path}'{font_opt}{shaping_opt}:expansion=none:fontsize={t_size}:fontcolor={t_color}:box=1:boxcolor={t_box}:boxborderw=10:x='{t_x}':y={t_y}[{nxt_tag}]"
                )
                cur_tag = nxt_tag

            v_filters.append(f"[{cur_tag}]null[{out_label}]")
            return ";".join(v_filters)

        drm_keyinfo = cls.prepare_output_drm(channel)
        hls_drm_opts = ["-hls_key_info_file", drm_keyinfo] if drm_keyinfo else []

        # BRANCH 1: Multi-Quality ABR Mode
        if mode == "multi":
            has_audio = bool(probe_info.get("has_audio", True)) if probe_info else cls.check_has_audio(source, drm_clearkey, user_agent, headers_str)

            multi_profiles_keys = channel.get("multi_profiles")
            if not multi_profiles_keys or not isinstance(multi_profiles_keys, list):
                multi_profiles_keys = ["720p", "480p", "360p"]

            valid_profiles = [p for p in multi_profiles_keys if p in QUALITY_PROFILES and p not in ("copy", "original", "multi")]
            if not valid_profiles:
                valid_profiles = ["720p", "480p", "360p"]
            # Always keep highest quality variant first so master playlist & .ts fallback prefer best resolution
            valid_profiles = sorted(valid_profiles, key=lambda p: QUALITY_PROFILES[p].get("height", 0), reverse=True)

            p_count = len(valid_profiles)
            split_labels = "".join([f"[v_raw_{i}]" for i in range(p_count)])

            filter_lines = []
            if has_visual_filters:
                top_p_info = QUALITY_PROFILES[valid_profiles[0]]
                master_w = w if has_custom_dim else (src_w or top_p_info.get("width", 1920))
                master_h = h if has_custom_dim else (src_h or top_p_info.get("height", 1080))
                master_graph = build_canvas_filter_graph(master_w, master_h, in_label=v_filter_in, out_label="v_master", skip_scale=bool(src_w and src_h and not has_custom_dim and aspect_ratio_mode == "pad"))
                filter_lines.append(master_graph)
                split_src = "[v_master]"
            else:
                split_src = f"[{v_filter_in}]"

            filter_lines.append(f"{split_src}split={p_count}{split_labels}")

            for i, p_key in enumerate(valid_profiles):
                p_info = QUALITY_PROFILES[p_key]
                pw = p_info["width"]
                ph = p_info["height"]
                pad_line = f"scale=w={pw}:h={ph}:force_original_aspect_ratio=decrease:flags=bicubic,pad={pw}:{ph}:'trunc((ow-iw)/4)*2':'trunc((oh-ih)/4)*2':color=black,setsar=1,format=yuv420p"
                if i == 0 and rtmp_push:
                    filter_lines.append(f"[v_raw_{i}]{pad_line}[v{i}_scaled];[v{i}_scaled]split=2[v{i}out][v{i}_rtmp]")
                else:
                    filter_lines.append(f"[v_raw_{i}]{pad_line}[v{i}out]")

            cmd += queue_opts
            cmd += ["-filter_complex", ";".join(filter_lines)]

            for i, p_key in enumerate(valid_profiles):
                p_info = QUALITY_PROFILES[p_key]
                cmd += [
                    "-map", f"[v{i}out]",
                    f"-c:v:{i}", "libx264",
                    "-preset", "veryfast",
                    f"-pix_fmt:v:{i}", "yuv420p",
                    f"-b:v:{i}", p_info["v_bitrate"],
                    f"-maxrate:v:{i}", p_info["maxrate"],
                    f"-bufsize:v:{i}", p_info["bufsize"],
                ]
                if has_audio:
                    cmd += ["-map", a_map] + get_audio_args(i)

            var_stream_map = " ".join([f"v:{i},a:{i}" if has_audio else f"v:{i}" for i in range(p_count)])
            cmd += [
                "-f", "hls",
                "-hls_time", hls_time,
                "-hls_list_size", hls_list_size,
                "-hls_flags", hls_flags_str,
            ] + hls_drm_opts + [
                "-master_pl_name", "index.m3u8",
                "-var_stream_map", var_stream_map,
                os.path.join(out_dir, "stream_%v.m3u8")
            ]
            if rtmp_push:
                top_p = QUALITY_PROFILES[valid_profiles[0]]
                cmd += [
                    "-map", "[v0_rtmp]",
                    "-c:v", "libx264",
                    "-preset", "veryfast",
                    "-pix_fmt", "yuv420p",
                    "-b:v", top_p["v_bitrate"],
                    "-maxrate", top_p["maxrate"],
                    "-bufsize", top_p["bufsize"]
                ]
                if has_audio:
                    cmd += ["-map", a_map] + get_audio_args()
                cmd += ["-f", "flv", rtmp_push]

        # BRANCH 2: Passthrough Copy Mode (No visual overlays/dimensions; keeps -c:v copy even with voice FX)
        elif mode == "copy" and not has_visual_filters:
            cmd += queue_opts
            cmd += ["-c:v", "copy"]
            cmd += ["-map", v_map]
            cmd += ["-map", a_map] + get_audio_args()
            cmd += [
                "-f", "hls",
                "-hls_time", hls_time,
                "-hls_list_size", hls_list_size,
                "-hls_flags", hls_flags_str,
                "-hls_segment_filename", seg_pattern,
            ] + hls_drm_opts + [
                hls_index
            ]
            if rtmp_push:
                cmd += [
                    "-c:v", "copy",
                    "-map", v_map,
                    "-map", a_map
                ] + get_audio_args() + ["-f", "flv", rtmp_push]

        # BRANCH 3: Single Quality Profile (144p through 2160p, original, smart, or copy-with-filters)
        else:
            if is_source_preserving_mode or has_custom_dim:
                v_bitrate, maxrate, bufsize = cls._calc_bitrate_for_resolution(w, h, src_bitrate=src_bitrate)
            else:
                profile = QUALITY_PROFILES.get(mode, QUALITY_PROFILES.get("smart", QUALITY_PROFILES["720p"]))
                v_bitrate = profile.get("v_bitrate", "2500k")
                maxrate = profile.get("maxrate", "2800k")
                bufsize = profile.get("bufsize", "5000k")

            cmd += queue_opts
            canvas_graph = build_canvas_filter_graph(w, h, in_label=v_filter_in, out_label="vout", skip_scale=keep_native_dims)

            if rtmp_push:
                full_graph = f"{canvas_graph};[vout]split=2[vout_hls][vout_rtmp]"
                cmd += [
                    "-filter_complex", full_graph,
                    "-map", "[vout_hls]",
                    "-c:v", "libx264",
                    "-preset", "veryfast",
                    "-pix_fmt", "yuv420p",
                    "-b:v", v_bitrate,
                    "-maxrate", maxrate,
                    "-bufsize", bufsize,
                    "-map", a_map
                ] + get_audio_args() + [
                    "-f", "hls",
                    "-hls_time", hls_time,
                    "-hls_list_size", hls_list_size,
                    "-hls_flags", hls_flags_str,
                    "-hls_segment_filename", seg_pattern,
                ] + hls_drm_opts + [
                    hls_index,
                    "-map", "[vout_rtmp]",
                    "-c:v", "libx264",
                    "-preset", "veryfast",
                    "-pix_fmt", "yuv420p",
                    "-b:v", v_bitrate,
                    "-maxrate", maxrate,
                    "-bufsize", bufsize,
                    "-map", a_map
                ] + get_audio_args() + ["-f", "flv", rtmp_push]
            else:
                cmd += [
                    "-filter_complex", canvas_graph,
                    "-map", "[vout]",
                    "-c:v", "libx264",
                    "-preset", "veryfast",
                    "-pix_fmt", "yuv420p",
                    "-b:v", v_bitrate,
                    "-maxrate", maxrate,
                    "-bufsize", bufsize,
                    "-map", a_map
                ] + get_audio_args() + [
                    "-f", "hls",
                    "-hls_time", hls_time,
                    "-hls_list_size", hls_list_size,
                    "-hls_flags", hls_flags_str,
                    "-hls_segment_filename", seg_pattern,
                ] + hls_drm_opts + [
                    hls_index
                ]

        return cmd

    @classmethod
    def _clean_hls_dir(cls, out_dir: str):
        try:
            for pattern in ("*.ts", "*.m3u8", "*.tmp"):
                for fpath in glob.glob(os.path.join(out_dir, pattern)):
                    try:
                        os.remove(fpath)
                    except Exception:
                        pass
        except Exception:
            pass

    @classmethod
    def start_stream(cls, channel_id: int, use_fallback: Optional[bool] = None) -> bool:
        with cls._lock:
            ch = JsonDB.get_channel(channel_id)
            if not ch:
                return False

            cls._kill_process(channel_id, ch.get("pid"))

            slug = cls.clean_slug(ch["slug"])
            if not slug:
                JsonDB.update_channel(channel_id, {"status": "error", "last_error": "Invalid channel slug"})
                return False

            fallback_url = str(ch.get("fallback_source_url", "") or "").strip()
            using_fb = bool(use_fallback) and bool(fallback_url)
            if use_fallback is False or (use_fallback is None):
                using_fb = False
                cls._backoff_until.pop(channel_id, None)
            cls._using_fallback[channel_id] = using_fb

            run_ch = dict(ch)
            if using_fb:
                run_ch["source_url"] = fallback_url

            out_dir = os.path.join(STREAMS_DIR, slug)
            os.makedirs(out_dir, exist_ok=True)
            cls._clean_hls_dir(out_dir)

            local_logo = None
            logo_url = run_ch.get("logo_url", "").strip()
            logo_mode = run_ch.get("logo_mode", "none").strip()
            if logo_url and logo_mode != "none":
                local_logo = cls.prepare_logo(slug, logo_url)
                if local_logo:
                    cls.log_channel_event(channel_id, slug, "INFO", f"Logo successfully cached: {local_logo}")
                else:
                    cls.log_channel_event(channel_id, slug, "WARNING", f"Could not download logo from {logo_url}, proceeding without watermark.")

            local_text = None
            overlay_text = run_ch.get("overlay_text", "").strip()
            if overlay_text:
                local_text = cls.prepare_text(slug, overlay_text, suffix="text")
                if local_text:
                    cls.log_channel_event(channel_id, slug, "INFO", f"Text overlay prepared: '{overlay_text}'")

            log_file_path = os.path.join(LOGS_DIR, f"{slug}.log")
            try:
                cmd = cls.build_ffmpeg_cmd(run_ch, out_dir, local_logo, local_text)
            except Exception as e:
                err_msg = f"Invalid stream configuration: {str(e)}"
                cls.log_channel_event(channel_id, slug, "ERROR", err_msg)
                JsonDB.update_channel(channel_id, {"status": "error", "pid": None, "last_error": err_msg})
                return False

            src_tag = "fallback" if using_fb else "primary"
            cls.log_channel_event(channel_id, slug, "INFO", f"Starting FFmpeg process in [{run_ch.get('transcode_mode')}] mode ({src_tag}).")

            log_fd = None
            try:
                log_fd = open(log_file_path, "a", encoding="utf-8")
                proc = subprocess.Popen(
                    cmd,
                    stdout=log_fd,
                    stderr=subprocess.STDOUT,
                    stdin=subprocess.DEVNULL,
                    preexec_fn=os.setsid if hasattr(os, "setsid") else None
                )
                cls._processes[channel_id] = proc
                cls._started_at[channel_id] = time.time()

                JsonDB.update_channel(channel_id, {
                    "status": "running",
                    "pid": proc.pid,
                    "active_source": src_tag,
                    "last_error": ""
                })
                return True
            except Exception as e:
                err_msg = f"Failed to spawn FFmpeg: {str(e)}"
                cls.log_channel_event(channel_id, slug, "ERROR", err_msg)
                JsonDB.update_channel(channel_id, {
                    "status": "error",
                    "pid": None,
                    "last_error": err_msg
                })
                return False
            finally:
                if log_fd is not None:
                    try:
                        log_fd.close()
                    except Exception:
                        pass

    @classmethod
    def stop_stream(cls, channel_id: int) -> bool:
        with cls._lock:
            ch = JsonDB.get_channel(channel_id)
            if not ch:
                return False
            pid = ch.get("pid")
            slug = ch.get("slug")

            cls._kill_process(channel_id, pid)
            cls._started_at.pop(channel_id, None)
            cls._backoff_until.pop(channel_id, None)
            cls._using_fallback.pop(channel_id, None)
            cls._failure_history.pop(channel_id, None)

            JsonDB.update_channel(channel_id, {
                "status": "offline",
                "active_source": "primary",
                "pid": None
            })

            cls.log_channel_event(channel_id, slug, "INFO", "Channel stopped by user.")
            return True

    @classmethod
    def restart_stream(cls, channel_id: int) -> bool:
        with cls._lock:
            cls.stop_stream(channel_id)
            time.sleep(0.3)
            return cls.start_stream(channel_id)

    @classmethod
    def _kill_process(cls, channel_id: int, recorded_pid: Optional[int] = None):
        proc = cls._processes.pop(channel_id, None)
        pid_to_kill = proc.pid if proc else recorded_pid

        if not pid_to_kill:
            return

        if proc and proc.poll() is not None:
            return

        pgid = None
        try:
            if hasattr(os, "getpgid"):
                pgid = os.getpgid(pid_to_kill)
        except Exception:
            pgid = None

        try:
            if pgid and hasattr(os, "killpg"):
                os.killpg(pgid, signal.SIGTERM)
            else:
                os.kill(pid_to_kill, signal.SIGTERM)
        except ProcessLookupError:
            pass
        except Exception:
            pass

        if proc:
            try:
                proc.wait(timeout=1.5)
                return
            except subprocess.TimeoutExpired:
                pass
            except Exception:
                pass
        else:
            time.sleep(0.4)

        try:
            if pgid and hasattr(os, "killpg"):
                os.killpg(pgid, signal.SIGKILL)
            else:
                os.kill(pid_to_kill, signal.SIGKILL)
        except ProcessLookupError:
            pass
        except Exception:
            pass

        if proc:
            try:
                proc.wait(timeout=1.5)
            except Exception:
                pass
        elif hasattr(os, "waitpid"):
            try:
                os.waitpid(pid_to_kill, os.WNOHANG)
            except Exception:
                pass

    @classmethod
    def _extract_last_log_error(cls, slug: str) -> str:
        last_err = "انقطع البث (Stream disconnected)"
        try:
            log_path = os.path.join(LOGS_DIR, f"{slug}.log")
            if os.path.exists(log_path):
                with open(log_path, "r", encoding="utf-8", errors="replace") as lf:
                    tail = lf.readlines()[-25:]
                for l in reversed(tail):
                    l_str = l.strip()
                    if any(w in l_str.lower() for w in ["error", "forbidden", "403", "404", "failed", "refused", "timeout", "invalid", "cannot", "end of file"]):
                        return l_str[:220]
        except Exception:
            pass
        return last_err

    @classmethod
    def _is_playlist_frozen(cls, ch: dict, slug: str, now: float) -> bool:
        cid = ch["id"]
        started_at = cls._started_at.get(cid, 0.0)
        if not started_at:
            return False
        try:
            buf = max(15, int(ch.get("buffer_duration", 30) or 30))
        except Exception:
            buf = 30
        grace = max(60, buf + 30)
        if (now - started_at) < grace:
            return False
        stream_dir = os.path.join(STREAMS_DIR, slug)
        idx_path = os.path.join(stream_dir, "index.m3u8")
        try:
            if not os.path.isfile(idx_path):
                return (now - started_at) > (grace + 20)
            # In multi-bitrate (ABR) mode, index.m3u8 is the master playlist written once,
            # while stream_*.m3u8 sub-playlists are updated continuously on each segment.
            m3u8_files = glob.glob(os.path.join(stream_dir, "*.m3u8"))
            if not m3u8_files:
                m3u8_files = [idx_path]
            latest_mtime = max(os.path.getmtime(p) for p in m3u8_files if os.path.isfile(p))
            return (now - latest_mtime) > max(60, buf + 30)
        except Exception:
            return False

    @classmethod
    def cleanup_stale_files(cls) -> dict:
        removed_dirs = 0
        removed_logos = 0
        now = time.time()
        try:
            channels = JsonDB.get_channels()
            valid_slugs = {cls.clean_slug(c.get("slug", "")) for c in channels if c.get("slug")}
            referenced_logos = {os.path.abspath(str(c.get("logo_url", ""))) for c in channels if c.get("logo_url")}

            if os.path.isdir(STREAMS_DIR):
                for entry in os.listdir(STREAMS_DIR):
                    epath = os.path.join(STREAMS_DIR, entry)
                    if os.path.isdir(epath) and entry not in valid_slugs:
                        try:
                            if (now - os.path.getmtime(epath)) > 120:
                                shutil.rmtree(epath, ignore_errors=True)
                                removed_dirs += 1
                        except Exception:
                            pass

            if os.path.isdir(LOGOS_DIR):
                for fname in os.listdir(LOGOS_DIR):
                    if fname.startswith("uploaded_logo_") or "_logo" not in fname:
                        continue
                    fpath = os.path.abspath(os.path.join(LOGOS_DIR, fname))
                    if fpath in referenced_logos:
                        continue
                    try:
                        if os.path.isfile(fpath) and (now - os.path.getmtime(fpath)) > (7 * 86400):
                            os.remove(fpath)
                            removed_logos += 1
                    except Exception:
                        pass
        except Exception:
            pass
        return {"removed_dirs": removed_dirs, "removed_logos": removed_logos}

    @classmethod
    def watchdog_loop(cls):
        while not cls._stop_watchdog:
            try:
                time.sleep(4)
                if cls._stop_watchdog:
                    break
                now = time.time()
                running_channels = JsonDB.get_running_channels()

                for ch in running_channels:
                    if cls._stop_watchdog:
                        break
                    cid = ch["id"]
                    pid = ch.get("pid")
                    slug = cls.clean_slug(ch.get("slug", ""))
                    auto_restart = ch.get("auto_restart", 1)

                    if now < cls._backoff_until.get(cid, 0.0):
                        continue

                    with cls._lock:
                        proc = cls._processes.get(cid)
                        is_alive = False
                        if proc:
                            is_alive = (proc.poll() is None)
                        elif pid:
                            try:
                                os.kill(pid, 0)
                                is_alive = True
                            except (OSError, ProcessLookupError):
                                is_alive = False

                    frozen = False
                    if is_alive and slug and cls._is_playlist_frozen(ch, slug, now):
                        frozen = True
                        with cls._lock:
                            cls._kill_process(cid, pid)
                        is_alive = False

                    if not is_alive:
                        # Re-check DB status under lock in case stop_stream ran concurrently
                        fresh = JsonDB.get_channel(cid)
                        if not fresh or fresh.get("status") != "running":
                            continue

                        last_err = "تجمّد البث (Playlist stalled - Auto-restarting)" if frozen else cls._extract_last_log_error(slug)
                        cls.log_channel_event(cid, slug, "WARNING", f"Stream interrupted: {last_err}")

                        recent = [t for t in cls._failure_history.get(cid, []) if (now - t) < 180]
                        recent.append(now)
                        cls._failure_history[cid] = recent
                        fail_count = len(recent)

                        if auto_restart:
                            fallback_url = str(fresh.get("fallback_source_url", "") or "").strip()
                            currently_fb = cls._using_fallback.get(cid, False)
                            use_fb = currently_fb
                            if fail_count >= 3 and fallback_url and not currently_fb:
                                use_fb = True
                                cls.log_channel_event(cid, slug, "WARNING", "Watchdog Failover: التحويل التلقائي إلى المصدر الاحتياطي.")
                                AlertManager.send_alert(
                                    f"failover_{cid}",
                                    f"🔄 تحويل تلقائي للمصدر الاحتياطي في القناة: {fresh.get('name')} ({slug})"
                                )
                            else:
                                AlertManager.send_alert(
                                    f"ch_down_{cid}",
                                    f"⚠️ انقطاع البث وإعادة التشغيل في القناة: {fresh.get('name')} ({slug})\nالسبب: {last_err}"
                                )

                            if fail_count >= 2:
                                backoff_sec = min(45, 5 * (fail_count - 1))
                                cls._backoff_until[cid] = now + backoff_sec

                            cls.log_channel_event(cid, slug, "INFO", f"Watchdog: Auto-restarting stream (attempt #{fail_count})...")
                            JsonDB.update_channel(cid, {
                                "restart_count": fresh.get("restart_count", 0) + 1,
                                "last_error": last_err
                            })
                            cls.start_stream(cid, use_fallback=use_fb)
                        else:
                            AlertManager.send_alert(
                                f"ch_down_{cid}",
                                f"❌ توقف القناة (بدون إعادة تلقائية): {fresh.get('name')} ({slug})\nالسبب: {last_err}"
                            )
                            JsonDB.update_channel(cid, {
                                "status": "offline",
                                "active_source": "primary",
                                "pid": None,
                                "last_error": last_err
                            })

                if (now - cls._last_cleanup_ts) >= 1800:
                    cls._last_cleanup_ts = now
                    cls.cleanup_stale_files()
                    try:
                        m = SystemMonitor.get_metrics()
                        if float(m.get("disk_percent", 0)) >= 90.0:
                            AlertManager.send_alert("disk_high", f"⚠️ تحذير امتلاء قرص السيرفر: {m.get('disk_percent')}%", cooldown=1800)
                    except Exception:
                        pass
            except Exception as e:
                print(f"[!] Watchdog loop warning: {e}")
                time.sleep(2)

    @classmethod
    def start_watchdog(cls):
        if cls._watchdog_thread and cls._watchdog_thread.is_alive():
            return
        cls._stop_watchdog = False
        cls._watchdog_thread = threading.Thread(target=cls.watchdog_loop, daemon=True)
        cls._watchdog_thread.start()

    @classmethod
    def shutdown_all(cls):
        cls._stop_watchdog = True
        with cls._lock:
            for cid in list(cls._processes.keys()):
                cls._kill_process(cid)

# ==============================================================================
# 8. SECURITY & AUTHENTICATION
# ==============================================================================

def get_secret_key() -> str:
    secret = JsonDB.get_setting("jwt_secret", "").strip()
    if not secret:
        secret = secrets.token_hex(32)
        JsonDB.set_setting("jwt_secret", secret)
    return secret

def create_session_token(username: str, role: str, password_hash: str = "") -> str:
    secret = get_secret_key()
    if not password_hash:
        u = JsonDB.get_user_by_username(username)
        password_hash = u.get("password_hash", "") if u else ""
    pw_fp = hashlib.sha256(password_hash.encode("utf-8")).hexdigest()[:12]
    payload = f"{username}|{role}|{int(time.time()) + 86400 * 7}|{pw_fp}"
    sig = hmac.new(secret.encode("utf-8"), payload.encode("utf-8"), hashlib.sha256).hexdigest()
    return f"{payload}|{sig}"

def verify_session_token(token_str: Optional[str]) -> Optional[dict]:
    if not token_str:
        return None
    try:
        parts = token_str.split("|")
        if len(parts) != 5:
            return None
        username, role, exp_str, pw_fp, sig = parts
        exp = int(exp_str)
        if time.time() > exp:
            return None
        secret = get_secret_key()
        check_payload = f"{username}|{role}|{exp_str}|{pw_fp}"
        expected_sig = hmac.new(secret.encode("utf-8"), check_payload.encode("utf-8"), hashlib.sha256).hexdigest()
        if not hmac.compare_digest(sig, expected_sig):
            return None
        user = JsonDB.get_user_by_username(username)
        if not user or user.get("status") != "active":
            return None
        expected_fp = hashlib.sha256(user.get("password_hash", "").encode("utf-8")).hexdigest()[:12]
        if not hmac.compare_digest(pw_fp, expected_fp):
            return None
        return {"username": user["username"], "role": user.get("role", role)}
    except Exception:
        return None

def get_current_user(request: Request) -> Optional[dict]:
    cookie_token = request.cookies.get("iptv_session")
    user = verify_session_token(cookie_token)
    if user:
        return user

    auth_header = request.headers.get("authorization", "")
    if auth_header.startswith("Bearer "):
        bearer_token = auth_header[7:].strip()
        user = verify_session_token(bearer_token)
        if user:
            return user

    return None

class SchedulerSupervisor:
    """Manages scheduled channel events and automatic fallback stream switching."""
    _thread = None
    _stop = False

    @classmethod
    def get_current_time(cls) -> datetime:
        tz_str = JsonDB.get_setting("timezone_offset", "3").replace("+", "")
        try:
            tz_offset = max(-12, min(14, int(tz_str)))
        except Exception:
            tz_offset = 3
        tz = timezone(timedelta(hours=tz_offset))
        return datetime.now(tz)

    @classmethod
    def _normalize_dt_str(cls, val: str) -> str:
        return str(val or "").strip().replace("T", " ")[:16]

    @classmethod
    def check_and_execute_schedules(cls):
        events = JsonDB.get_scheduler_events()
        if not events:
            return

        now = cls.get_current_time()
        now_str = now.strftime("%Y-%m-%d %H:%M")
        channels = {c["id"]: c for c in JsonDB.get_channels()}

        channel_events: Dict[int, List[dict]] = {}
        for ev in events:
            cid = ev.get("channel_id")
            if cid not in channel_events:
                channel_events[cid] = []
            channel_events[cid].append(ev)

        for cid, ev_list in channel_events.items():
            ch = channels.get(cid)
            if not ch:
                continue

            active_event = None
            for ev in ev_list:
                s_time = cls._normalize_dt_str(ev.get("start_time", ""))
                e_time = cls._normalize_dt_str(ev.get("end_time", ""))
                if s_time and e_time and s_time <= now_str <= e_time:
                    active_event = ev
                    break

            if active_event:
                if ch.get("source_url") != active_event["source_url"]:
                    print(f"[*] Scheduler: Activating event '{active_event.get('title')}' for channel {ch['name']} ({ch['slug']})")
                    JsonDB.update_channel(cid, {"source_url": active_event["source_url"]})
                    JsonDB.update_scheduler_event(active_event["id"], {"status": "active"})
                    if ch.get("status") == "running":
                        StreamSupervisor.restart_stream(cid)
            else:
                fallback = ch.get("fallback_source_url", "").strip()
                if fallback and ch.get("source_url") != fallback:
                    print(f"[*] Scheduler: Event window passed. Reverting channel {ch['name']} to fallback: {fallback}")
                    JsonDB.update_channel(cid, {"source_url": fallback})
                    if ch.get("status") == "running":
                        StreamSupervisor.restart_stream(cid)

                for ev in ev_list:
                    e_time = cls._normalize_dt_str(ev.get("end_time", ""))
                    if e_time and e_time < now_str and ev.get("status") != "finished":
                        JsonDB.update_scheduler_event(ev["id"], {"status": "finished"})

    @classmethod
    def start(cls):
        if cls._thread and cls._thread.is_alive():
            return
        cls._stop = False

        def _runner():
            while not cls._stop:
                try:
                    cls.check_and_execute_schedules()
                except Exception as e:
                    print(f"[!] Scheduler error: {e}")
                time.sleep(10)

        cls._thread = threading.Thread(target=_runner, daemon=True)
        cls._thread.start()
        print("[+] Channel Event Scheduler supervisor started.")

    @classmethod
    def stop(cls):
        cls._stop = True

# ==============================================================================
# 9. EMBEDDED WEB DASHBOARD TEMPLATE (ARABIC & ENGLISH + DOMAIN / IP INTEGRATION)
# ==============================================================================

HTML_DASHBOARD = f"""<!DOCTYPE html>
<html lang="ar" dir="rtl" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>IPTV Rebroadcast Panel</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/hls.js@~1/dist/hls.min.js"></script>
    <script type="importmap">
    {{
        "imports": {{
            "p2p-media-loader-core": "https://cdn.jsdelivr.net/npm/p2p-media-loader-core@^4/dist/p2p-media-loader-core.es.min.js",
            "p2p-media-loader-hlsjs": "https://cdn.jsdelivr.net/npm/p2p-media-loader-hlsjs@^4/dist/p2p-media-loader-hlsjs.es.min.js"
        }}
    }}
    </script>
    <script>
        tailwind.config = {{
            darkMode: 'class',
            theme: {{
                extend: {{
                    colors: {{
                        brand: {{ 50: '#f0fdf4', 500: '#22c55e', 600: '#16a34a', 700: '#15803d' }},
                        dark: {{ 800: '#1e293b', 900: '#0f172a', 950: '#020617' }}
                    }}
                }}
            }}
        }}
    </script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800&family=Inter:wght@400;500;600;700&display=swap');
        body {{ font-family: 'Cairo', 'Inter', sans-serif; }}
        .ltr {{ direction: ltr; font-family: 'Inter', sans-serif; }}
        .rtl {{ direction: rtl; font-family: 'Cairo', sans-serif; }}
        .glass {{ background: rgba(30, 41, 59, 0.7); backdrop-filter: blur(12px); border: 1px solid rgba(255, 255, 255, 0.08); }}
        .pulse-live {{ animation: pulse 1.8s infinite; }}
        @keyframes pulse {{ 0%, 100% {{ opacity: 1; }} 50% {{ opacity: 0.35; }} }}
        ::-webkit-scrollbar {{ width: 6px; height: 6px; }}
        ::-webkit-scrollbar-track {{ background: #0f172a; }}
        ::-webkit-scrollbar-thumb {{ background: #334155; border-radius: 4px; }}
    </style>
</head>
<body class="bg-dark-950 text-slate-100 min-h-screen flex flex-col">

    <!-- Top Navigation Bar -->
    <header class="glass sticky top-0 z-40 border-b border-slate-800/80">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
            <div class="flex items-center gap-3">
                <div class="w-10 h-10 rounded-xl bg-gradient-to-tr from-brand-600 to-blue-500 flex items-center justify-center shadow-lg shadow-brand-500/20">
                    <svg class="w-6 h-6 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 10l4.553-2.276A1 1 0 0121 8.618v6.764a1 1 0 01-1.447.894L15 14M5 18h8a2 2 0 002-2V8a2 2 0 00-2-2H5a2 2 0 00-2 2v8a2 2 0 002 2z"/></svg>
                </div>
                <div>
                    <h1 class="text-lg font-bold tracking-tight text-white flex items-center gap-2">
                        IPTV REBROADCAST PANEL
                        <span class="text-xs font-semibold px-2 py-0.5 rounded-full bg-brand-500/20 text-brand-500 border border-brand-500/30">Live Pro</span>
                    </h1>
                    <div class="flex items-center gap-2 text-xs text-slate-400">
                        <span class="inline-flex items-center gap-1 text-emerald-400 font-mono">
                            <span class="w-1.5 h-1.5 rounded-full bg-emerald-400 pulse-live"></span>
                            <span id="header-server-host">IPTV Host</span>
                        </span>
                        <span>•</span>
                        <span class="font-mono text-slate-400" id="header-vps-ip">IP: {VPS_PUBLIC_IP}</span>
                    </div>
                </div>
            </div>

            <!-- Top Controls -->
            <div class="flex items-center gap-3">
                <button onclick="toggleLanguage()" class="px-3 py-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 text-xs font-semibold border border-slate-700 transition flex items-center gap-1.5 text-slate-200">
                    <span id="lang-flag">🌐</span>
                    <span id="lang-btn-text">English</span>
                </button>

                <button onclick="openM3UModal()" class="flex px-3 py-1.5 rounded-lg bg-blue-600/20 hover:bg-blue-600/30 text-blue-400 border border-blue-500/30 text-xs font-semibold items-center gap-1.5 transition">
                    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-4l-4 4m0 0l-4-4m4 4V4"/></svg>
                    <span data-i18n="m3u_button">قوائم M3U</span>
                </button>

                <button onclick="logout()" class="px-3 py-1.5 rounded-lg bg-red-600/20 hover:bg-red-600/30 text-red-400 border border-red-500/30 text-xs font-semibold flex items-center gap-1.5 transition">
                    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 16l4-4m0 0l-4-4m4 4H7m6 4v1a3 3 0 01-3 3H6a3 3 0 01-3-3V7a3 3 0 013-3h4a3 3 0 013 3v1"/></svg>
                    <span data-i18n="logout">خروج</span>
                </button>
            </div>
        </div>
    </header>

    <!-- Main Container -->
    <main class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-6 flex-1 w-full space-y-6">

        <!-- Server Connection Status Banner -->
        <div class="glass rounded-2xl p-4 border border-brand-500/30 bg-brand-500/5 flex flex-col md:flex-row items-center justify-between gap-4">
            <div class="flex items-center gap-3">
                <div class="p-2.5 rounded-xl bg-brand-500/20 text-brand-400">
                    <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z"/></svg>
                </div>
                <div>
                    <h3 class="text-sm font-bold text-white flex items-center gap-2 flex-wrap">
                        <span>خادم البث المباشر (Direct IPTV Streaming Server)</span>
                        <span class="px-2 py-0.5 rounded-full text-[10px] font-bold bg-emerald-500/20 text-emerald-400 border border-emerald-500/30">ONLINE</span>
                        <span id="banner-cf-status" class="px-2 py-0.5 rounded-full text-[10px] font-bold bg-slate-800 text-slate-300 border border-slate-700">Cloudflare: جاري الفحص...</span>
                    </h3>
                    <p class="text-xs text-slate-300 font-mono mt-0.5">
                        رابط الخادم المباشر: <span id="banner-server-url" class="text-brand-400 font-bold"></span> | عنوان IP المكتشف: <span class="text-blue-400">{VPS_PUBLIC_IP}</span>
                    </p>
                </div>
            </div>
            <div class="flex items-center gap-2 w-full md:w-auto">
                <button onclick="copyMainM3u()" class="w-full md:w-auto px-3.5 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-slate-200 text-xs font-semibold border border-slate-700 flex items-center justify-center gap-1.5 transition">
                    <svg class="w-4 h-4 text-brand-400" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 5H6a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2v-1M8 5a2 2 0 002 2h2a2 2 0 002-2M8 5a2 2 0 012-2h2a2 2 0 012 2m0 0h2a2 2 0 012 2v3m2 4H10m0 0l3-3m-3 3l3 3"/></svg>
                    <span>نسخ رابط M3U المباشر للسيرفر</span>
                </button>
            </div>
        </div>

        <!-- Server Performance & Viewers Overview Cards -->
        <div class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-5 gap-4">
            <!-- CPU Card -->
            <div class="glass rounded-2xl p-4 border border-slate-800">
                <div class="flex items-center justify-between mb-2">
                    <span class="text-xs font-medium text-slate-400" data-i18n="cpu_usage">استهلاك المعالج</span>
                    <span class="p-1.5 bg-blue-500/10 text-blue-400 rounded-lg">
                        <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 3v2m6-2v2M9 19v2m6-2v2M5 9H3m2 6H3m18-6h-2m2 6h-2M7 19h10a2 2 0 002-2V7a2 2 0 00-2-2H7a2 2 0 00-2 2v10a2 2 0 002 2zM9 9h6v6H9V9z"/></svg>
                    </span>
                </div>
                <div class="flex items-baseline justify-between">
                    <span class="text-2xl font-black text-white" id="stat-cpu">0%</span>
                    <span class="text-xs text-slate-400" id="stat-cpu-cores">Active</span>
                </div>
                <div class="w-full bg-slate-800 rounded-full h-1.5 mt-3 overflow-hidden">
                    <div id="bar-cpu" class="bg-blue-500 h-1.5 rounded-full transition-all duration-500" style="width: 0%"></div>
                </div>
            </div>

            <!-- RAM Card -->
            <div class="glass rounded-2xl p-4 border border-slate-800">
                <div class="flex items-center justify-between mb-2">
                    <span class="text-xs font-medium text-slate-400" data-i18n="ram_usage">الذاكرة العشوائية</span>
                    <span class="p-1.5 bg-brand-500/10 text-brand-400 rounded-lg">
                        <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 11H5m14 0a2 2 0 012 2v6a2 2 0 01-2 2H5a2 2 0 01-2-2v-6a2 2 0 012-2m14 0V9a2 2 0 00-2-2M5 11V9a2 2 0 012-2m0 0V5a2 2 0 012-2h6a2 2 0 012 2v2M7 7h10"/></svg>
                    </span>
                </div>
                <div class="flex items-baseline justify-between">
                    <span class="text-2xl font-black text-white" id="stat-ram">0%</span>
                    <span class="text-xs text-slate-400" id="stat-ram-text">0 / 0 GB</span>
                </div>
                <div class="w-full bg-slate-800 rounded-full h-1.5 mt-3 overflow-hidden">
                    <div id="bar-ram" class="bg-brand-500 h-1.5 rounded-full transition-all duration-500" style="width: 0%"></div>
                </div>
            </div>

            <!-- Total Live Viewers Card -->
            <div class="glass rounded-2xl p-4 border border-emerald-500/30 bg-emerald-500/5 col-span-2 sm:col-span-1">
                <div class="flex items-center justify-between mb-2">
                    <span class="text-xs font-semibold text-emerald-400" data-i18n="live_viewers">المشاهدون الآن</span>
                    <span class="p-1.5 bg-emerald-500/20 text-emerald-400 rounded-lg">
                        <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"/><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M2.458 12C3.732 7.943 7.523 5 12 5c4.478 0 8.268 2.943 9.542 7-1.274 4.057-5.064 7-9.542 7-4.477 0-8.268-2.943-9.542-7z"/></svg>
                    </span>
                </div>
                <div class="flex items-baseline justify-between">
                    <div class="flex items-center gap-2">
                        <span class="w-2.5 h-2.5 rounded-full bg-emerald-400 pulse-live"></span>
                        <span class="text-2xl font-black text-white" id="stat-viewers">0</span>
                    </div>
                    <span class="text-xs text-slate-400" data-i18n="all_links_label">عبر كل الروابط</span>
                </div>
                <div class="w-full bg-slate-800 rounded-full h-1.5 mt-3 overflow-hidden">
                    <div id="bar-viewers" class="bg-emerald-400 h-1.5 rounded-full transition-all duration-500" style="width: 100%"></div>
                </div>
            </div>

            <!-- Active Streams Card -->
            <div class="glass rounded-2xl p-4 border border-slate-800">
                <div class="flex items-center justify-between mb-2">
                    <span class="text-xs font-medium text-slate-400" data-i18n="active_streams">القنوات النشطة</span>
                    <span class="p-1.5 bg-emerald-500/10 text-emerald-400 rounded-lg">
                        <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5.636 18.364a9 9 0 010-12.728m12.728 0a9 9 0 010 12.728m-9.9-2.829a5 5 0 010-7.07m7.072 0a5 5 0 010 7.07M13 12a1 1 0 11-2 0 1 1 0 012 0z"/></svg>
                    </span>
                </div>
                <div class="flex items-baseline justify-between">
                    <span class="text-2xl font-black text-emerald-400" id="stat-live">0</span>
                    <span class="text-xs text-slate-400" id="stat-total-channels">إجمالي: 0</span>
                </div>
                <div class="w-full bg-slate-800 rounded-full h-1.5 mt-3 overflow-hidden">
                    <div id="bar-live" class="bg-emerald-500 h-1.5 rounded-full transition-all duration-500" style="width: 0%"></div>
                </div>
            </div>

            <!-- Disk / Storage Card -->
            <div class="glass rounded-2xl p-4 border border-slate-800">
                <div class="flex items-center justify-between mb-2">
                    <span class="text-xs font-medium text-slate-400" data-i18n="disk_usage">مساحة التخزين</span>
                    <span class="p-1.5 bg-amber-500/10 text-amber-400 rounded-lg">
                        <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 7v10c0 2.21 3.582 4 8 4s8-1.79 8-4V7M4 7c0 2.21 3.582 4 8 4s8-1.79 8-4M4 7c0-2.21 3.582-4 8-4s8 1.79 8 4m0 5c0 2.21-3.582 4-8 4s-8-1.79-8-4"/></svg>
                    </span>
                </div>
                <div class="flex items-baseline justify-between">
                    <span class="text-2xl font-black text-white" id="stat-disk">0%</span>
                    <span class="text-xs text-slate-400" id="stat-disk-text">0 / 0 GB</span>
                </div>
                <div class="w-full bg-slate-800 rounded-full h-1.5 mt-3 overflow-hidden">
                    <div id="bar-disk" class="bg-amber-500 h-1.5 rounded-full transition-all duration-500" style="width: 0%"></div>
                </div>
            </div>
        </div>

        <!-- Navigation Tabs -->
        <div class="flex border-b border-slate-800 text-sm font-semibold gap-2 overflow-x-auto pb-1">
            <button onclick="switchTab('channels')" id="tab-btn-channels" class="px-4 py-2 text-brand-500 border-b-2 border-brand-500 flex items-center gap-2 transition">
                <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 10h16M4 14h16M4 18h16"/></svg>
                <span data-i18n="tab_channels">إدارة القنوات والبث</span>
            </button>
            <button onclick="switchTab('rtmp')" id="tab-btn-rtmp" class="px-4 py-2 text-slate-400 hover:text-white border-b-2 border-transparent flex items-center gap-2 transition">
                <svg class="w-4 h-4 text-red-500" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 10l4.553-2.276A1 1 0 0121 8.618v6.764a1 1 0 01-1.447.894L15 14M5 18h8a2 2 0 002-2V8a2 2 0 00-2-2H5a2 2 0 00-2 2v8a2 2 0 002 2z"/></svg>
                <span>📡 بثوث RTMP (Restream)</span>
            </button>
            <button onclick="switchTab('scheduler')" id="tab-btn-scheduler" class="px-4 py-2 text-slate-400 hover:text-white border-b-2 border-transparent flex items-center gap-2 transition">
                <svg class="w-4 h-4 text-purple-400" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 7V3m8 4V3m-9 8h10M5 21h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z"/></svg>
                <span>🗓️ جدولة القنوات (Event Scheduler)</span>
            </button>
            <button onclick="switchTab('users')" id="tab-btn-users" class="px-4 py-2 text-slate-400 hover:text-white border-b-2 border-transparent flex items-center gap-2 transition">
                <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 4.354a4 4 0 110 5.292M15 21H3v-1a6 6 0 0112 0v1zm0 0h6v-1a6 6 0 00-9-5.197M13 7a4 4 0 11-8 0 4 4 0 018 0z"/></svg>
                <span data-i18n="tab_users">المستخدمين والتصاريح</span>
            </button>
            <button onclick="switchTab('service')" id="tab-btn-service" class="px-4 py-2 text-slate-400 hover:text-white border-b-2 border-transparent flex items-center gap-2 transition">
                <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.826-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.826-3.31 2.37-2.37.996.608 2.296.07 2.572-1.065z"/><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"/></svg>
                <span data-i18n="tab_service">خدمة النظام Systemd</span>
            </button>
            <button onclick="switchTab('xtream_proxy')" id="tab-btn-xtream_proxy" class="px-4 py-2 text-slate-400 hover:text-white border-b-2 border-transparent flex items-center gap-2 transition">
                <svg class="w-4 h-4 text-amber-400" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z"/></svg>
                <span class="font-bold text-amber-400">⚡ خادم إكستريم بدومينك (Xtream)</span>
            </button>
            <button onclick="switchTab('monitor')" id="tab-btn-monitor" class="px-4 py-2 text-slate-400 hover:text-white border-b-2 border-transparent flex items-center gap-2 transition">
                <svg class="w-4 h-4 text-emerald-400" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z"/></svg>
                <span>📊 مراقبة البث والمشاهدين</span>
            </button>
            <button onclick="switchTab('logs')" id="tab-btn-logs" class="px-4 py-2 text-slate-400 hover:text-white border-b-2 border-transparent flex items-center gap-2 transition">
                <svg class="w-4 h-4 text-rose-400" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z"/></svg>
                <span>🛡️ السجلات والأمان</span>
            </button>
            <button onclick="switchTab('p2p')" id="tab-btn-p2p" class="px-4 py-2 text-slate-400 hover:text-white border-b-2 border-transparent flex items-center gap-2 transition">
                <svg class="w-4 h-4 text-cyan-400" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8.684 13.342C8.886 12.938 9 12.482 9 12c0-.482-.114-.938-.316-1.342m0 2.684a3 3 0 110-2.684m0 2.684l6.632 3.316m-6.632-6l6.632-3.316m0 0a3 3 0 105.367-2.684 3 3 0 00-5.367 2.684zm0 9.316a3 3 0 105.368 2.684 3 3 0 00-5.368-2.684z"/></svg>
                <span class="font-bold text-cyan-400">🌐 P2P Distribution</span>
            </button>
        </div>

        <!-- TAB 1: CHANNELS MANAGEMENT -->
        <section id="panel-channels" class="space-y-4">
            <div class="flex flex-col sm:flex-row items-center justify-between gap-3">
                <div class="relative w-full sm:w-80">
                    <input type="text" id="search-input" onkeyup="filterChannels()" placeholder="بحث عن قناة..." data-i18n-placeholder="search_placeholder" class="w-full bg-slate-900 border border-slate-700/80 rounded-xl px-4 py-2.5 text-sm text-white focus:outline-none focus:border-brand-500 pl-10">
                    <span class="absolute left-3 top-3 text-slate-500">
                        <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z"/></svg>
                    </span>
                </div>
                <div class="flex flex-wrap items-center gap-2 w-full sm:w-auto">
                    <button onclick="openXtreamModal()" class="w-full sm:w-auto px-4 py-2.5 rounded-xl bg-gradient-to-r from-amber-600 to-orange-600 hover:from-amber-500 hover:to-orange-500 text-white text-sm font-semibold flex items-center justify-center gap-2 shadow-lg shadow-orange-600/20 transition">
                        <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-8l-4-4m0 0L8 8m4-4v12"/></svg>
                        <span>📡 إعادة بث إكستريم (Xtream / M3U)</span>
                    </button>
                    <button onclick="openAddChannelModal()" class="w-full sm:w-auto px-4 py-2.5 rounded-xl bg-brand-600 hover:bg-brand-500 text-white text-sm font-semibold flex items-center justify-center gap-2 shadow-lg shadow-brand-600/20 transition">
                        <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 4v16m8-8H4"/></svg>
                        <span data-i18n="add_channel">إضافة قناة جديدة</span>
                    </button>
                </div>
            </div>

            <div class="glass rounded-2xl border border-slate-800 overflow-hidden shadow-xl">
                <div class="overflow-x-auto">
                    <table class="w-full text-right text-sm">
                        <thead class="bg-slate-900/80 text-xs font-semibold text-slate-400 uppercase tracking-wider border-b border-slate-800">
                            <tr>
                                <th class="px-6 py-4" data-i18n="th_channel">القناة والاسم</th>
                                <th class="px-6 py-4" data-i18n="th_mode">وضع الجودة</th>
                                <th class="px-6 py-4" data-i18n="th_status">الحالة</th>
                                <th class="px-6 py-4" data-i18n="th_viewers">المشاهدين الآن</th>
                                <th class="px-6 py-4" data-i18n="th_pid">المعرف PID</th>
                                <th class="px-6 py-4" data-i18n="th_autorestart">إعادة التشغيل</th>
                                <th class="px-6 py-4 text-center" data-i18n="th_actions">التحكم والعمليات</th>
                            </tr>
                        </thead>
                        <tbody id="channels-tbody" class="divide-y divide-slate-800/60">
                            <tr>
                                <td colspan="7" class="px-6 py-12 text-center text-slate-500">
                                    <div class="flex flex-col items-center justify-center">
                                        <svg class="w-8 h-8 text-slate-600 animate-spin mb-2" fill="none" viewBox="0 0 24 24"><circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle><path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8v8H4z"></path></svg>
                                        <span data-i18n="loading">جاري تحميل القنوات...</span>
                                    </div>
                                </td>
                            </tr>
                        </tbody>
                    </table>
                </div>
            </div>
        </section>

        <!-- TAB RTMP: RTMP RESTREAM MANAGEMENT (قسم إعادة البث عبر RTMP) -->
        <section id="panel-rtmp" class="space-y-4 hidden">
            <div class="flex flex-col sm:flex-row items-center justify-between gap-3">
                <div>
                    <h2 class="text-lg font-bold text-white flex items-center gap-2">
                        <span class="w-3 h-3 rounded-full bg-red-500 animate-pulse"></span>
                        <span>إدارة وإعادة البث عبر RTMP (Restreamer)</span>
                    </h2>
                    <p class="text-xs text-slate-400">إعادة توجيه أي مصدر بث مباشر تلقائياً إلى YouTube Live, Facebook Live, Twitch, TikTok, أو أي خادم RTMP خارجي</p>
                </div>
                <div class="flex items-center gap-2 w-full sm:w-auto">
                    <button onclick="openAddRtmpModal()" class="w-full sm:w-auto px-4 py-2.5 rounded-xl bg-red-600 hover:bg-red-500 text-white text-sm font-semibold flex items-center justify-center gap-2 shadow-lg shadow-red-600/20 transition">
                        <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 4v16m8-8H4"/></svg>
                        <span>إضافة إعادة بث RTMP جديدة</span>
                    </button>
                </div>
            </div>

            <div class="glass rounded-2xl border border-slate-800 overflow-hidden shadow-xl">
                <div class="overflow-x-auto">
                    <table class="w-full text-right text-sm">
                        <thead class="bg-slate-900/80 text-xs font-semibold text-slate-400 uppercase tracking-wider border-b border-slate-800">
                            <tr>
                                <th class="px-6 py-4">اسم البث</th>
                                <th class="px-6 py-4">رابط المصدر (Source)</th>
                                <th class="px-6 py-4">وجهة RTMP الخارجية</th>
                                <th class="px-6 py-4">وضع الجودة</th>
                                <th class="px-6 py-4">الحالة</th>
                                <th class="px-6 py-4 font-mono">PID</th>
                                <th class="px-6 py-4 text-center">التحكم والعمليات</th>
                            </tr>
                        </thead>
                        <tbody id="rtmp-tbody" class="divide-y divide-slate-800/60">
                        </tbody>
                    </table>
                </div>
            </div>
        </section>

        <!-- TAB: CHANNEL SCHEDULER -->
        <section id="panel-scheduler" class="space-y-4 hidden">
            <div class="flex flex-col sm:flex-row items-center justify-between gap-3">
                <div>
                    <h2 class="text-lg font-bold text-white flex items-center gap-2">
                        <span class="w-3 h-3 rounded-full bg-purple-500 animate-pulse"></span>
                        <span>جدولة القنوات التلقائية (Channel Event Scheduler)</span>
                    </h2>
                    <p class="text-xs text-slate-400">حدد مواعيد بث المباريات والفعاليات، وسيقوم السيرفر بالتحويل التلقائي للمصدر والرجوع للمصدر الاحتياطي بعد الانتهاء</p>
                </div>
                <div class="flex items-center gap-2 w-full sm:w-auto">
                    <div class="glass px-3 py-1.5 rounded-xl border border-slate-700 flex items-center gap-2 text-xs text-slate-300">
                        <span>⏰ توقيت اللوحة:</span>
                        <select id="scheduler-tz-select" onchange="saveSchedulerTimezone(this.value)" class="bg-slate-900 border border-slate-700 rounded px-2 py-0.5 text-xs text-purple-400 font-bold focus:outline-none">
                            <option value="0">GMT+0</option>
                            <option value="1">GMT+1</option>
                            <option value="2">GMT+2 (مصر / ليبيا)</option>
                            <option value="3" selected>GMT+3 (السعودية / العراق / قطر)</option>
                            <option value="4">GMT+4 (الإمارات / عمان)</option>
                        </select>
                        <span id="scheduler-live-clock" class="font-mono text-purple-300 font-bold"></span>
                    </div>
                    <button onclick="openAddSchedulerModal()" class="px-4 py-2.5 rounded-xl bg-purple-600 hover:bg-purple-500 text-white text-sm font-semibold flex items-center justify-center gap-2 shadow-lg shadow-purple-600/20 transition">
                        <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 4v16m8-8H4"/></svg>
                        <span>إضافة حدث مجدول جديد</span>
                    </button>
                </div>
            </div>

            <div class="glass rounded-2xl border border-slate-800 overflow-hidden shadow-xl">
                <div class="overflow-x-auto">
                    <table class="w-full text-right text-sm">
                        <thead class="bg-slate-900/80 text-xs font-semibold text-slate-400 uppercase tracking-wider border-b border-slate-800">
                            <tr>
                                <th class="px-6 py-4">اسم الحدث</th>
                                <th class="px-6 py-4">القناة المستهدفة</th>
                                <th class="px-6 py-4">وقت البداية</th>
                                <th class="px-6 py-4">وقت النهاية</th>
                                <th class="px-6 py-4">رابط بث الحدث</th>
                                <th class="px-6 py-4">الحالة</th>
                                <th class="px-6 py-4 text-center">التحكم</th>
                            </tr>
                        </thead>
                        <tbody id="scheduler-tbody" class="divide-y divide-slate-800/60">
                        </tbody>
                    </table>
                </div>
            </div>
        </section>

        <!-- TAB 2: USERS MANAGEMENT -->
        <section id="panel-users" class="space-y-4 hidden">
            <div class="flex items-center justify-between">
                <div>
                    <h2 class="text-lg font-bold text-white" data-i18n="users_title">إدارة المستخدمين والمشاهدين</h2>
                    <p class="text-xs text-slate-400" data-i18n="users_subtitle">أنشئ حسابات مشاهدين بروابط خاصة لحماية البث من المشاركة غير المصرح بها</p>
                </div>
                <button onclick="openAddUserModal()" class="px-4 py-2.5 rounded-xl bg-blue-600 hover:bg-blue-500 text-white text-sm font-semibold flex items-center gap-2 shadow-lg shadow-blue-600/20 transition">
                    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M18 9v3m0 0v3m0-3h3m-3 0h-3m-2-5a4 4 0 11-8 0 4 4 0 018 0zM3 20a6 6 0 0112 0v1H3v-1z"/></svg>
                    <span data-i18n="add_user">إضافة مستخدم</span>
                </button>
            </div>

            <div class="glass rounded-2xl border border-slate-800 overflow-x-auto shadow-xl">
                <table class="w-full text-right text-sm">
                    <thead class="bg-slate-900/80 text-xs font-semibold text-slate-400 uppercase tracking-wider border-b border-slate-800">
                        <tr>
                            <th class="px-4 py-4" data-i18n="th_username">اسم المستخدم</th>
                            <th class="px-4 py-4" data-i18n="th_role">الرتبة</th>
                            <th class="px-4 py-4" data-i18n="th_user_status">الحالة</th>
                            <th class="px-4 py-4">الانتهاء والاتصالات</th>
                            <th class="px-4 py-4" data-i18n="th_token">رمز الوصول (Token)</th>
                            <th class="px-4 py-4 text-center" data-i18n="th_actions">العمليات</th>
                        </tr>
                    </thead>
                    <tbody id="users-tbody" class="divide-y divide-slate-800/60">
                    </tbody>
                </table>
            </div>
        </section>

        <!-- TAB 3: SYSTEMD SERVICE & SETTINGS -->
        <section id="panel-service" class="space-y-6 hidden">
            <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                <!-- Systemd Auto-Install Card -->
                <div class="glass rounded-2xl p-6 border border-slate-800 space-y-4">
                    <div class="flex items-center gap-3">
                        <div class="w-10 h-10 rounded-xl bg-purple-500/10 text-purple-400 flex items-center justify-center">
                            <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 11H5m14 0a2 2 0 012 2v6a2 2 0 01-2 2H5a2 2 0 01-2-2v-6a2 2 0 012-2m14 0V9a2 2 0 00-2-2M5 11V9a2 2 0 012-2m0 0V5a2 2 0 012-2h6a2 2 0 012 2v2M7 7h10"/></svg>
                        </div>
                        <div>
                            <h3 class="text-base font-bold text-white" data-i18n="systemd_title">خدمة التشغيل التلقائي (Systemd)</h3>
                            <p class="text-xs text-slate-400" data-i18n="systemd_desc">تشغيل اللوحة تلقائياً كخدمة خلفية على Ubuntu VPS حتى بعد إغلاق SSH أو إعادة التشغيل</p>
                        </div>
                    </div>

                    <p class="text-xs text-slate-300 leading-relaxed" data-i18n="systemd_help">
                        اضغط الزر أدناه لإنشاء ملف الخدمة <code class="bg-slate-900 px-1 py-0.5 rounded text-purple-300">iptv-panel.service</code> وتفعيله بنقرة واحدة.
                    </p>

                    <button onclick="installSystemdService()" class="w-full py-2.5 px-4 rounded-xl bg-purple-600 hover:bg-purple-500 text-white font-semibold text-sm shadow-lg shadow-purple-600/20 transition flex items-center justify-center gap-2">
                        <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 7H5a2 2 0 00-2 2v9a2 2 0 002 2h14a2 2 0 002-2V9a2 2 0 00-2-2h-3m-1 4l-3 3m0 0l-3-3m3 3V4"/></svg>
                        <span data-i18n="install_service_btn">تثبيت وتفعيل خدمة Systemd الآن</span>
                    </button>

                    <div id="service-output" class="hidden bg-slate-950 p-3 rounded-xl border border-slate-800 text-xs font-mono text-slate-300 whitespace-pre-wrap max-h-48 overflow-y-auto"></div>
                </div>

                <!-- Admin Password Change Card -->
                <div class="glass rounded-2xl p-6 border border-slate-800 space-y-4">
                    <div class="flex items-center gap-3">
                        <div class="w-10 h-10 rounded-xl bg-brand-500/10 text-brand-400 flex items-center justify-center">
                            <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 15v2m-6 4h12a2 2 0 002-2v-6a2 2 0 00-2-2H6a2 2 0 00-2 2v6a2 2 0 002 2zm10-10V7a4 4 0 00-8 0v4h8z"/></svg>
                        </div>
                        <div>
                            <h3 class="text-base font-bold text-white" data-i18n="change_pwd_title">تغيير كلمة مرور المدير</h3>
                            <p class="text-xs text-slate-400" data-i18n="change_pwd_desc">تأمين حساب الإدارة بكلمة مرور قوية</p>
                        </div>
                    </div>

                    <form onsubmit="changeAdminPassword(event)" class="space-y-3">
                        <div>
                            <label class="block text-xs font-semibold text-slate-400 mb-1" data-i18n="new_password">كلمة المرور الجديدة</label>
                            <input type="password" id="new-password" required minlength="6" class="w-full bg-slate-900 border border-slate-700/80 rounded-xl px-4 py-2 text-sm text-white focus:outline-none focus:border-brand-500">
                        </div>
                        <div>
                            <label class="block text-xs font-semibold text-slate-400 mb-1" data-i18n="confirm_password">تأكيد كلمة المرور</label>
                            <input type="password" id="confirm-password" required minlength="6" class="w-full bg-slate-900 border border-slate-700/80 rounded-xl px-4 py-2 text-sm text-white focus:outline-none focus:border-brand-500">
                        </div>
                        <button type="submit" class="w-full py-2.5 px-4 rounded-xl bg-brand-600 hover:bg-brand-500 text-white font-semibold text-sm shadow-lg shadow-brand-600/20 transition">
                            <span data-i18n="save_password_btn">حفظ كلمة المرور</span>
                        </button>
                    </form>
                </div>

                <!-- Custom Domain & Host Configuration Card -->
                <div class="glass rounded-2xl p-6 border border-slate-800 space-y-4 md:col-span-2">
                    <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                        <div class="flex items-center gap-3">
                            <div class="w-10 h-10 rounded-xl bg-cyan-500/10 text-cyan-400 flex items-center justify-center">
                                <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 12a9 9 0 01-9 9m9-9a9 9 0 00-9-9m9 9H3m9 9a9 9 0 01-9-9m9 9c1.657 0 3-4.03 3-9s-1.343-9-3-9m0 18c-1.657 0-3-4.03-3-9s1.343-9 3-9m-9 9a9 9 0 019-9"/></svg>
                            </div>
                            <div>
                                <h3 class="text-base font-bold text-white">ربط النطاق / الدومين ونفق Cloudflare</h3>
                                <p class="text-xs text-slate-400">ربط اللوحة بدومين مخصص لروابط البث وقوائم M3U ومتابعة حالة النفق</p>
                            </div>
                        </div>
                        <div class="flex items-center gap-2">
                            <span id="cf-tunnel-status-pill" class="px-2.5 py-1 rounded-full text-[11px] font-bold bg-slate-800 text-slate-300 border border-slate-700">Cloudflare: ...</span>
                            <button type="button" onclick="restartCloudflareTunnel()" class="px-3 py-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 text-cyan-300 border border-cyan-500/30 text-xs font-semibold transition">إعادة تشغيل النفق</button>
                        </div>
                    </div>

                    <form onsubmit="saveDomainSettings(event)" class="space-y-4">
                        <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                            <div>
                                <label class="block text-xs font-semibold text-slate-300 mb-1">اسم النطاق المخصص (Custom Domain)</label>
                                <input type="text" id="setting-custom-domain" placeholder="مثال: https://tv.mydomain.com أو mydomain.com" class="w-full bg-slate-900 border border-slate-700/80 rounded-xl px-4 py-2 text-sm text-white focus:outline-none focus:border-cyan-500">
                                <p class="text-[10px] text-slate-500 mt-1">
                                    الحالة الحالية: <span id="domain-active-status" class="text-emerald-400 font-mono">يعمل تلقائياً على عنوان السيرفر</span>
                                </p>
                            </div>
                            <div>
                                <label class="block text-xs font-semibold text-slate-300 mb-1">رمز نفق Cloudflare Tunnel Token (اختياري)</label>
                                <input type="password" id="setting-cf-token" placeholder="اتركه فارغاً للاعتماد على التوكن المدمج" class="w-full bg-slate-900 border border-slate-700/80 rounded-xl px-4 py-2 text-sm text-white focus:outline-none focus:border-cyan-500">
                                <p class="text-[10px] text-slate-500 mt-1">اختياري لمن يرغب بتغيير التوكن من الواجهة.</p>
                            </div>
                        </div>

                        <div class="flex flex-col sm:flex-row gap-2 pt-2">
                            <button type="submit" class="px-6 py-2.5 rounded-xl bg-cyan-600 hover:bg-cyan-500 text-white font-semibold text-xs shadow-lg shadow-cyan-600/20 transition flex items-center justify-center gap-2">
                                <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"/></svg>
                                <span>حفظ إعدادات الدومين</span>
                            </button>
                            <button type="button" onclick="clearCustomDomain()" class="px-5 py-2.5 rounded-xl bg-slate-800 hover:bg-slate-700 text-slate-300 font-semibold text-xs transition flex items-center justify-center gap-2">
                                <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16"/></svg>
                                <span>إلغاء الربط والاعتماد على التلقائي</span>
                            </button>
                        </div>
                    </form>
                </div>

                <!-- Website & Stream Protection Card -->
                <div class="glass rounded-2xl p-6 border border-slate-800 space-y-4">
                    <div class="flex items-center gap-3">
                        <div class="w-10 h-10 rounded-xl bg-emerald-500/10 text-emerald-400 flex items-center justify-center">
                            <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z"/></svg>
                        </div>
                        <div>
                            <h3 class="text-base font-bold text-white">حماية روابط البث لموقعك</h3>
                            <p class="text-xs text-slate-400">تحكم في أمان البث دون التأثير على عمل موقعك الخارجي</p>
                        </div>
                    </div>

                    <form onsubmit="saveSecurityAndAlertSettings(event)" class="space-y-3">
                        <label class="flex items-start gap-2.5 p-3 rounded-xl bg-slate-900/70 border border-slate-800 cursor-pointer">
                            <input type="checkbox" id="setting-require-token" class="mt-0.5 rounded bg-slate-900 text-emerald-500">
                            <div>
                                <div class="text-xs font-bold text-white">إلزام رمز التوكن (?token=) لروابط البث المباشر</div>
                                <p class="text-[10px] text-amber-300 mt-0.5">مهم للمواقع: اتركه غير مفعّل إذا كان موقعك الخارجي يأخذ روابط m3u8 مباشرة للزوار بدون توكن.</p>
                            </div>
                        </label>
                        <div>
                            <label class="block text-xs font-semibold text-slate-300 mb-1">الدومينات المسموح لها بتضمين البث (اختياري)</label>
                            <input type="text" id="setting-allowed-domains" placeholder="مثال: mysite.com, tv.mysite.com (فارغ = مفتوح للكل)" class="w-full bg-slate-900 border border-slate-700/80 rounded-xl px-4 py-2 text-xs text-white focus:outline-none focus:border-emerald-500">
                            <p class="text-[10px] text-slate-500 mt-1">يمنع المواقع الأخرى من سرقة بث موقعك عند تفعيله.</p>
                        </div>
                        <button type="submit" class="w-full py-2.5 px-4 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white font-semibold text-xs shadow-lg shadow-emerald-600/20 transition">حفظ إعدادات الحماية</button>
                    </form>
                </div>

                <!-- Telegram & Webhook Alerts Card -->
                <div class="glass rounded-2xl p-6 border border-slate-800 space-y-4">
                    <div class="flex items-center gap-3">
                        <div class="w-10 h-10 rounded-xl bg-blue-500/10 text-blue-400 flex items-center justify-center">
                            <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 17h5l-1.405-1.405A2.032 2.032 0 0118 14.158V11a6.002 6.002 0 00-4-5.659V5a2 2 0 10-4 0v.341C7.67 6.165 6 8.388 6 11v3.159c0 .538-.214 1.055-.595 1.436L4 17h5m6 0v1a3 3 0 11-6 0v-1m6 0H9"/></svg>
                        </div>
                        <div>
                            <h3 class="text-base font-bold text-white">تنبيهات تلغرام و Webhook الفورية</h3>
                            <p class="text-xs text-slate-400">إشعار فوري عند انقطاع قناة، التحويل للاحتياط، أو امتلاء القرص</p>
                        </div>
                    </div>

                    <form onsubmit="saveSecurityAndAlertSettings(event)" class="space-y-3">
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
                            <div>
                                <label class="block text-xs font-semibold text-slate-300 mb-1">Telegram Bot Token</label>
                                <input type="password" id="setting-tg-token" placeholder="123456:ABC-..." class="w-full bg-slate-900 border border-slate-700/80 rounded-xl px-3 py-2 text-xs text-white focus:outline-none focus:border-blue-500">
                            </div>
                            <div>
                                <label class="block text-xs font-semibold text-slate-300 mb-1">Telegram Chat ID</label>
                                <input type="text" id="setting-tg-chat" placeholder="-100123456789" class="w-full bg-slate-900 border border-slate-700/80 rounded-xl px-3 py-2 text-xs text-white focus:outline-none focus:border-blue-500">
                            </div>
                        </div>
                        <div>
                            <label class="block text-xs font-semibold text-slate-300 mb-1">Webhook URL (اختياري - Discord / مخصص)</label>
                            <input type="text" id="setting-webhook-url" placeholder="https://example.com/webhook" class="w-full bg-slate-900 border border-slate-700/80 rounded-xl px-3 py-2 text-xs text-white focus:outline-none focus:border-blue-500">
                        </div>
                        <div class="flex gap-2">
                            <button type="submit" class="flex-1 py-2.5 px-4 rounded-xl bg-blue-600 hover:bg-blue-500 text-white font-semibold text-xs transition">حفظ التنبيهات</button>
                            <button type="button" onclick="testAlertSettings()" class="px-4 py-2.5 rounded-xl bg-slate-800 hover:bg-slate-700 text-blue-300 border border-blue-500/30 font-semibold text-xs transition">إرسال تجريبي</button>
                        </div>
                    </form>
                </div>

                <!-- Backup & Restore Card -->
                <div class="glass rounded-2xl p-6 border border-slate-800 space-y-4 md:col-span-2">
                    <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                        <div class="flex items-center gap-3">
                            <div class="w-10 h-10 rounded-xl bg-amber-500/10 text-amber-400 flex items-center justify-center">
                                <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 7H5a2 2 0 00-2 2v9a2 2 0 002 2h14a2 2 0 002-2V9a2 2 0 00-2-2h-3m-1 4l-3 3m0 0l-3-3m3 3V4"/></svg>
                            </div>
                            <div>
                                <h3 class="text-base font-bold text-white">النسخ الاحتياطي والاستعادة (Backup &amp; Restore)</h3>
                                <p class="text-xs text-slate-400">حفظ نسخة احتياطية كاملة للقنوات والمستخدمين والجدولة والإعدادات أو استعادتها بنقرة</p>
                            </div>
                        </div>
                        <div class="flex flex-wrap items-center gap-2">
                            <button type="button" onclick="downloadBackup()" class="px-4 py-2 rounded-xl bg-amber-600 hover:bg-amber-500 text-white font-semibold text-xs transition">تحميل نسخة احتياطية</button>
                            <label class="px-4 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-slate-200 border border-slate-700 font-semibold text-xs cursor-pointer transition">
                                <span>استعادة من ملف JSON</span>
                                <input type="file" id="backup-restore-file" accept=".json,application/json" onchange="restoreBackupFile(this)" class="hidden">
                            </label>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- TAB: XTREAM PROXY & SERVER -->
        <section id="panel-xtream_proxy" class="space-y-6 hidden">
            <!-- Header Banner -->
            <div class="glass rounded-2xl p-6 border border-slate-800 bg-gradient-to-r from-amber-950/20 via-slate-900 to-indigo-950/20">
                <div class="flex flex-col md:flex-row items-start md:items-center justify-between gap-4">
                    <div class="flex items-center gap-4">
                        <div class="w-12 h-12 rounded-2xl bg-amber-500/10 border border-amber-500/20 text-amber-400 flex items-center justify-center text-xl shadow-lg shadow-amber-500/10">
                            ⚡
                        </div>
                        <div>
                            <h2 class="text-lg font-bold text-white flex items-center gap-2">
                                خادم إكستريم الشامل وإعادة البث الكامل بدومينك
                                <span id="xtream-proxy-status-badge" class="px-2.5 py-0.5 rounded-full text-[10px] font-bold bg-emerald-500/10 text-emerald-400 border border-emerald-500/20">نشط وجاهز</span>
                            </h2>
                            <p class="text-xs text-slate-400 mt-1">
                                يحول سيرفرك ودومينك إلى خادم Xtream Codes حقيقي متكامل لبث جميع القنوات، الباقات، الأفلام والمسلسلات تحت اسم دومينك بالكامل وبدون كشف المزود الأصلي وبدون استهلاك المعالج.
                            </p>
                        </div>
                    </div>
                    <div class="flex items-center gap-2 w-full md:w-auto">
                        <button type="button" onclick="refreshXtreamProxyCache()" class="px-4 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-slate-200 text-xs font-semibold flex items-center gap-2 transition">
                            <svg class="w-4 h-4 text-amber-400" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15"/></svg>
                            تحديث الباقات والذاكرة
                        </button>
                    </div>
                </div>
            </div>

            <!-- Prominent Visual Loading Status Banner (Requirement 3) -->
            <div id="xp-loading-box" class="hidden p-4 rounded-2xl bg-gradient-to-r from-amber-950/70 via-slate-900 to-indigo-950/70 border border-amber-500/50 shadow-2xl space-y-2.5 animate-pulse">
                <div class="flex items-center justify-between">
                    <div class="flex items-center gap-3">
                        <div class="w-9 h-9 rounded-xl bg-amber-500/20 text-amber-400 flex items-center justify-center animate-spin">
                            <svg class="w-5 h-5" fill="none" viewBox="0 0 24 24"><circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle><path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8v8H4z"></path></svg>
                        </div>
                        <div>
                            <h4 id="xp-loading-title" class="text-xs font-bold text-amber-300">جاري المعالجة...</h4>
                            <p id="xp-loading-msg" class="text-[11px] text-slate-300">يرجى الانتظار، جاري التواصل مع السيرفر وتحديث البيانات...</p>
                        </div>
                    </div>
                    <span class="text-[10px] px-2.5 py-1 rounded-full bg-amber-500/20 text-amber-300 font-mono font-bold animate-pulse">جاري التحميل...</span>
                </div>
                <div class="w-full bg-slate-800/80 rounded-full h-1.5 overflow-hidden">
                    <div class="bg-gradient-to-r from-amber-500 via-orange-500 to-emerald-500 h-full w-full rounded-full animate-pulse"></div>
                </div>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
                <!-- Upstream Settings Card -->
                <div class="glass rounded-2xl p-6 border border-slate-800 space-y-5">
                    <div class="flex items-center justify-between border-b border-slate-800/80 pb-3">
                        <div class="flex items-center gap-2.5">
                            <div class="w-8 h-8 rounded-lg bg-indigo-500/10 text-indigo-400 flex items-center justify-center font-bold text-sm">1</div>
                            <h3 class="text-sm font-bold text-white">بيانات سيرفر الإكستريم الأصلي (المزود)</h3>
                        </div>
                        <label class="relative inline-flex items-center cursor-pointer">
                            <input type="checkbox" id="xtream-proxy-enable-toggle" checked class="sr-only peer">
                            <div class="w-11 h-6 bg-slate-800 peer-focus:outline-none rounded-full peer peer-checked:after:translate-x-full rtl:peer-checked:after:-translate-x-full peer-checked:after:border-white after:content-[''] after:absolute after:top-[2px] after:start-[2px] after:bg-white after:border-slate-300 after:border after:rounded-full after:h-5 after:w-5 after:transition-all peer-checked:bg-amber-500"></div>
                            <span class="ms-2 text-xs font-medium text-slate-300">مفعل</span>
                        </label>
                    </div>

                    <div class="space-y-3.5 text-xs">
                        <div>
                            <label class="block text-slate-400 mb-1 font-medium">رابط سيرفر المزود (Server Host URL)</label>
                            <input type="text" id="xp-host" placeholder="http://one75.org:80" class="w-full bg-slate-900 border border-slate-700 rounded-xl px-3.5 py-2 text-white font-mono text-xs focus:outline-none focus:border-amber-500">
                        </div>
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                            <div>
                                <label class="block text-slate-400 mb-1 font-medium">اسم المستخدم الأصلي (Upstream User)</label>
                                <input type="text" id="xp-user" placeholder="QJr9xdl6Wt" class="w-full bg-slate-900 border border-slate-700 rounded-xl px-3.5 py-2 text-white font-mono text-xs focus:outline-none focus:border-amber-500">
                            </div>
                            <div>
                                <label class="block text-slate-400 mb-1 font-medium">كلمة المرور الأصلية (Upstream Pass)</label>
                                <input type="text" id="xp-pass" placeholder="bEA5JU3BwN" class="w-full bg-slate-900 border border-slate-700 rounded-xl px-3.5 py-2 text-white font-mono text-xs focus:outline-none focus:border-amber-500">
                            </div>
                        </div>
                        <div>
                            <label class="block text-slate-400 mb-1 font-medium">هوية مشغل الوسائط للاتصال بالمزود (User-Agent Spoofing)</label>
                            <input type="text" id="xp-ua" value="VLC/3.0.18 LibVLC/3.0.18" class="w-full bg-slate-900 border border-slate-700 rounded-xl px-3.5 py-2 text-white font-mono text-xs focus:outline-none focus:border-amber-500">
                            <span class="text-[10px] text-slate-500 mt-1 block">تمنع شاشة الرسوم المتحركة أو الحظر وتجعل السيرفر يرسل البث الرياضي الأصلي دائماً.</span>
                        </div>

                        <!-- Dedicated Client Credentials & Limits Box -->
                        <div class="p-3.5 bg-slate-950/80 rounded-xl border border-emerald-500/30 space-y-2.5">
                            <div class="flex items-center justify-between flex-wrap gap-1.5">
                                <label class="text-xs font-bold text-emerald-400 flex items-center gap-1.5">
                                    <span>🔑 بيانات دخول المشتركين وحد الاتصال (تخصيص كامل)</span>
                                </label>
                                <span id="xp-active-conns-badge" class="text-[10px] px-2 py-0.5 rounded bg-emerald-500/20 text-emerald-300 font-semibold font-mono">المتصلون الآن: 0 / ∞</span>
                            </div>
                            <p class="text-[10px] text-slate-400">حدد بيانات الدخول وعدد الأجهزة وتاريخ انتهاء الاشتراك لحساب إعادة البث:</p>
                            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-2.5">
                                <div>
                                    <label class="block text-slate-400 mb-1 text-[10px] font-medium">اسم المستخدم (Client User)</label>
                                    <input type="text" id="xp-client-user" placeholder="user1" class="w-full bg-slate-900 border border-emerald-500/40 rounded-xl px-3 py-1.5 text-white font-mono text-xs focus:outline-none focus:border-emerald-400">
                                </div>
                                <div>
                                    <label class="block text-slate-400 mb-1 text-[10px] font-medium">كلمة المرور (Client Pass)</label>
                                    <input type="text" id="xp-client-pass" placeholder="123456" class="w-full bg-slate-900 border border-emerald-500/40 rounded-xl px-3 py-1.5 text-white font-mono text-xs focus:outline-none focus:border-emerald-400">
                                </div>
                                <div>
                                    <label class="block text-slate-400 mb-1 text-[10px] font-medium">عدد المتصلين (0 = مفتوح)</label>
                                    <input type="number" id="xp-client-max-conns" min="0" value="0" placeholder="مثال: 50" class="w-full bg-slate-900 border border-emerald-500/40 rounded-xl px-3 py-1.5 text-white font-mono text-xs focus:outline-none focus:border-emerald-400">
                                </div>
                                <div>
                                    <label class="block text-slate-400 mb-1 text-[10px] font-medium">تاريخ الانتهاء (اختياري)</label>
                                    <input type="date" id="xp-client-exp-date" class="w-full bg-slate-900 border border-emerald-500/40 rounded-xl px-3 py-1.5 text-white font-mono text-xs focus:outline-none focus:border-emerald-400">
                                </div>
                            </div>
                        </div>

                        <!-- Anti-Freeze & Speed Boost Settings -->
                        <div class="p-3.5 bg-amber-950/20 rounded-xl border border-amber-500/30 space-y-2.5">
                            <div class="flex items-center justify-between flex-wrap gap-1.5">
                                <label class="text-xs font-bold text-amber-400">⚡ تقوية البث ومنع التقطيع والتسريع (Anti-Freeze Relay)</label>
                                <span id="xp-relay-status-badge" class="text-[10px] px-2 py-0.5 rounded bg-amber-500/20 text-amber-300 font-mono">قنوات موزّعة الآن: 0</span>
                            </div>
                            <label class="flex items-start gap-2 cursor-pointer">
                                <input type="checkbox" id="xp-shared-relay" checked class="mt-0.5 rounded bg-slate-900 text-amber-500">
                                <span class="text-[11px] text-slate-200 leading-relaxed">
                                    تفعيل التوزيع المشترك الذكي <span class="text-emerald-400 font-semibold">(اتصال واحد فقط بالمزود الأصلي يغذي كل المتصلين لديك بدون تقطيع)</span>
                                </span>
                            </label>
                            <div>
                                <label class="block text-slate-400 mb-1 text-[10px] font-medium">حجم الذاكرة المسبقة للانطلاق السريع ومنع التقطيع:</label>
                                <select id="xp-buffer-kb" class="w-full bg-slate-900 border border-amber-500/40 rounded-xl px-3 py-1.5 text-white text-xs focus:outline-none focus:border-amber-400">
                                    <option value="256">256 KB — فتح قناة فوري جداً (تأخير أقل ما يمكن)</option>
                                    <option value="512" selected>512 KB — متوازن وسريع بدون تقطيع (موصى به)</option>
                                    <option value="1024">1024 KB — حماية قصوى ضد تذبذب الإنترنت والمزود</option>
                                    <option value="2048">2048 KB — كاش ضخمة للبث عالي الجودة 4K/FHD</option>
                                </select>
                            </div>
                        </div>

                        <!-- Action Buttons (with loading spinners) -->
                        <div class="pt-2 flex flex-col sm:flex-row items-stretch sm:items-center gap-2.5">
                            <button type="button" onclick="saveXtreamProxyConfig()" id="btn-xp-save" class="px-5 py-2.5 rounded-xl bg-gradient-to-r from-amber-600 to-orange-600 hover:from-amber-500 hover:to-orange-500 text-white font-bold text-xs shadow-lg shadow-amber-600/20 transition flex-1 flex items-center justify-center gap-2">
                                <span>💾 حفظ الإعدادات والبيانات</span>
                            </button>
                            <button type="button" onclick="testXtreamProxyConnection()" id="btn-xp-test" class="px-4 py-2.5 rounded-xl bg-slate-800 hover:bg-slate-700 text-white font-bold text-xs flex items-center justify-center gap-2 transition">
                                <svg class="w-4 h-4 text-emerald-400" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z"/></svg>
                                <span>اختبار الاتصال بالمزود</span>
                            </button>
                        </div>
                        <button type="button" onclick="warmXtreamCache()" id="btn-xp-warm" class="w-full py-2.5 px-4 rounded-xl bg-slate-800/90 hover:bg-slate-700 border border-amber-500/30 text-amber-300 hover:text-amber-200 font-bold text-xs flex items-center justify-center gap-2 transition">
                            <span>⚡ التخزين المسبق فائق السرعة للكاش (قنوات + أفلام + مسلسلات)</span>
                        </button>
                        <div id="xp-test-result" class="hidden p-3.5 rounded-xl text-xs font-mono"></div>
                    </div>
                </div>

                <!-- Client Access Links Card -->
                <div class="glass rounded-2xl p-6 border border-slate-800 space-y-5">
                    <div class="flex items-center gap-2.5 border-b border-slate-800/80 pb-3">
                        <div class="w-8 h-8 rounded-lg bg-emerald-500/10 text-emerald-400 flex items-center justify-center font-bold text-sm">2</div>
                        <div>
                            <h3 class="text-sm font-bold text-white">بيانات الاشتراك بدومينك لتشغيلها على التطبيقات</h3>
                            <p class="text-[11px] text-slate-400">استخدم هذه البيانات في برامج IPTV Smarters و TiviMate و VLC</p>
                        </div>
                    </div>

                    <div class="space-y-3.5 text-xs">
                        <div class="p-3 bg-slate-900/90 rounded-xl border border-slate-800 space-y-2">
                            <div class="text-[11px] font-bold text-amber-400 uppercase tracking-wider">بيانات تطبيق IPTV Smarters Pro / TiviMate</div>
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-2 text-xs">
                                <div>
                                    <span class="text-slate-400 block text-[10px]">Server URL (عنوان السيرفر):</span>
                                    <div class="flex items-center justify-between bg-slate-950 px-2.5 py-1.5 rounded-lg border border-slate-800 font-mono text-white text-[11px] mt-0.5">
                                        <span id="xp-display-host" class="truncate">https://mxaplus2.de5.net</span>
                                        <button type="button" onclick="copyText('xp-display-host')" class="text-amber-400 hover:text-amber-300 text-[10px] font-bold ms-2">نسخ</button>
                                    </div>
                                </div>
                                <div>
                                    <span class="text-slate-400 block text-[10px]">Port (المنفذ):</span>
                                    <div class="flex items-center justify-between bg-slate-950 px-2.5 py-1.5 rounded-lg border border-slate-800 font-mono text-white text-[11px] mt-0.5">
                                        <span id="xp-display-port">443</span>
                                        <button type="button" onclick="copyText('xp-display-port')" class="text-amber-400 hover:text-amber-300 text-[10px] font-bold ms-2">نسخ</button>
                                    </div>
                                </div>
                                <div>
                                    <span class="text-slate-400 block text-[10px]">Username (اسم المستخدم):</span>
                                    <div class="flex items-center justify-between bg-slate-950 px-2.5 py-1.5 rounded-lg border border-slate-800 font-mono text-emerald-400 text-[11px] mt-0.5">
                                        <span id="xp-display-user">user1</span>
                                        <button type="button" onclick="copyText('xp-display-user')" class="text-amber-400 hover:text-amber-300 text-[10px] font-bold ms-2">نسخ</button>
                                    </div>
                                </div>
                                <div>
                                    <span class="text-slate-400 block text-[10px]">Password (كلمة المرور):</span>
                                    <div class="flex items-center justify-between bg-slate-950 px-2.5 py-1.5 rounded-lg border border-slate-800 font-mono text-emerald-400 text-[11px] mt-0.5">
                                        <span id="xp-display-pass">123456</span>
                                        <button type="button" onclick="copyText('xp-display-pass')" class="text-amber-400 hover:text-amber-300 text-[10px] font-bold ms-2">نسخ</button>
                                    </div>
                                </div>
                            </div>
                        </div>

                        <div>
                            <span class="text-slate-400 block text-[11px] font-bold mb-1">رابط ملف M3U الشامل بدومينك (لبرامج VLC والشاشات الذكية):</span>
                            <div class="flex items-center bg-slate-900 border border-slate-800 rounded-xl px-3 py-2">
                                <input type="text" id="xp-display-m3u" readonly class="flex-1 bg-transparent text-white font-mono text-xs focus:outline-none select-all truncate">
                                <button type="button" onclick="copyInputText('xp-display-m3u')" class="px-3 py-1 bg-amber-500/10 hover:bg-amber-500/20 text-amber-400 rounded-lg text-xs font-bold border border-amber-500/30 ms-2 transition">
                                    نسخ الرابط
                                </button>
                            </div>
                        </div>

                        <div>
                            <span class="text-slate-400 block text-[11px] font-bold mb-1">رابط Xtream API المباشر:</span>
                            <div class="flex items-center bg-slate-900 border border-slate-800 rounded-xl px-3 py-2">
                                <input type="text" id="xp-display-api" readonly class="flex-1 bg-transparent text-white font-mono text-xs focus:outline-none select-all truncate">
                                <button type="button" onclick="copyInputText('xp-display-api')" class="px-3 py-1 bg-amber-500/10 hover:bg-amber-500/20 text-amber-400 rounded-lg text-xs font-bold border border-amber-500/30 ms-2 transition">
                                    نسخ الرابط
                                </button>
                            </div>
                        </div>

                        <div class="p-3 bg-emerald-950/20 border border-emerald-500/20 rounded-xl text-[11px] text-emerald-300 flex items-start gap-2">
                            <span class="text-emerald-400 text-sm">💡</span>
                            <span><strong>ميزة حصرية:</strong> يمكنك إضافة عدة مستخدمين من تبويب "المستخدمين والتصاريح" وتوزيع الروابط عليهم بأسماء مستخدمين وكلمات مرور مختلفة تماماً عن حساب المزود الأصلي!</span>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- TAB 7: LIVE MONITOR & CONNECTIONS -->
        <section id="panel-monitor" class="space-y-6 hidden">
            <div class="glass rounded-2xl border border-slate-800 p-5 space-y-5">
                <div class="flex flex-wrap items-center justify-between gap-3 border-b border-slate-800 pb-4">
                    <div>
                        <h2 class="text-base font-bold text-white flex items-center gap-2">📊 لوحة المراقبة الحية والمشاهدين</h2>
                        <p class="text-xs text-slate-400 mt-1">متابعة الاتصالات النشطة، بثوث FFmpeg، وموزعات البث المشتركة (Relays) لحظياً</p>
                    </div>
                    <div class="flex items-center gap-3">
                        <span class="text-xs text-emerald-400 font-semibold" id="monitor-summary">0 مشاهد • 0 IP</span>
                        <button onclick="loadMonitorOverview()" class="px-3.5 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-xs text-white font-semibold transition">🔄 تحديث الآن</button>
                    </div>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-2 gap-5">
                    <!-- Active Viewer Sessions -->
                    <div class="bg-slate-900/70 rounded-xl border border-slate-800 p-4 space-y-3">
                        <h3 class="text-sm font-bold text-emerald-400">👥 المشاهدون والاتصالات النشطة</h3>
                        <div class="overflow-x-auto">
                            <table class="w-full text-xs text-right">
                                <thead class="text-slate-400 border-b border-slate-800">
                                    <tr>
                                        <th class="py-2 px-2">المستخدم</th>
                                        <th class="py-2 px-2">IP</th>
                                        <th class="py-2 px-2">القناة / البث</th>
                                        <th class="py-2 px-2">اتصالات</th>
                                        <th class="py-2 px-2">إجراء</th>
                                    </tr>
                                </thead>
                                <tbody id="monitor-sessions-body" class="divide-y divide-slate-800/60 text-slate-200">
                                    <tr><td colspan="5" class="py-4 text-center text-slate-500">جاري التحميل...</td></tr>
                                </tbody>
                            </table>
                        </div>
                    </div>

                    <!-- Active Shared Relays -->
                    <div class="bg-slate-900/70 rounded-xl border border-slate-800 p-4 space-y-3">
                        <h3 class="text-sm font-bold text-amber-400">⚡ موزعات Xtream المشتركة (Shared Relays)</h3>
                        <div class="overflow-x-auto">
                            <table class="w-full text-xs text-right">
                                <thead class="text-slate-400 border-b border-slate-800">
                                    <tr>
                                        <th class="py-2 px-2">المعرف / القناة</th>
                                        <th class="py-2 px-2">المشتركون</th>
                                        <th class="py-2 px-2">الذاكرة</th>
                                        <th class="py-2 px-2">إجراء</th>
                                    </tr>
                                </thead>
                                <tbody id="monitor-relays-body" class="divide-y divide-slate-800/60 text-slate-200">
                                    <tr><td colspan="4" class="py-4 text-center text-slate-500">جاري التحميل...</td></tr>
                                </tbody>
                            </table>
                        </div>
                    </div>
                </div>

                <!-- Active FFmpeg Processes -->
                <div class="bg-slate-900/70 rounded-xl border border-slate-800 p-4 space-y-3">
                    <h3 class="text-sm font-bold text-sky-400">🎬 عمليات FFmpeg النشطة للقنوات المحلية</h3>
                    <div class="overflow-x-auto">
                        <table class="w-full text-xs text-right">
                            <thead class="text-slate-400 border-b border-slate-800">
                                <tr>
                                    <th class="py-2 px-2">القناة</th>
                                    <th class="py-2 px-2">PID</th>
                                    <th class="py-2 px-2">مدة التشغيل</th>
                                    <th class="py-2 px-2">المصدر</th>
                                    <th class="py-2 px-2">المشاهدون</th>
                                    <th class="py-2 px-2">إجراء</th>
                                </tr>
                            </thead>
                            <tbody id="monitor-ffmpeg-body" class="divide-y divide-slate-800/60 text-slate-200">
                                <tr><td colspan="6" class="py-4 text-center text-slate-500">جاري التحميل...</td></tr>
                            </tbody>
                        </table>
                    </div>
                </div>
            </div>
        </section>

        <!-- TAB 8: STREAM LOGS & SECURITY AUDIT -->
        <section id="panel-logs" class="space-y-6 hidden">
            <div class="glass rounded-2xl border border-slate-800 p-5 space-y-5">
                <div class="flex flex-wrap items-center justify-between gap-3 border-b border-slate-800 pb-4">
                    <div>
                        <h2 class="text-base font-bold text-white flex items-center gap-2">🛡️ سجل أعطال البث والأمان</h2>
                        <p class="text-xs text-slate-400 mt-1">متابعة آخر أحداث القنوات وانقطاعات البث، وعناوين IP المقيدة مؤقتاً</p>
                    </div>
                    <div class="flex flex-wrap items-center gap-2">
                        <select id="logs-level-filter" onchange="loadAuditLogs()" class="bg-slate-900 border border-slate-700 rounded-xl px-3 py-2 text-xs text-white">
                            <option value="">كل المستويات</option>
                            <option value="ERROR">ERROR فقط</option>
                            <option value="WARNING">WARNING فقط</option>
                            <option value="INFO">INFO فقط</option>
                        </select>
                        <input type="text" id="logs-search-input" onkeyup="loadAuditLogs()" placeholder="بحث في السجل..." class="bg-slate-900 border border-slate-700 rounded-xl px-3 py-2 text-xs text-white w-44">
                        <button onclick="loadAuditLogs()" class="px-3.5 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-xs text-white font-semibold transition">🔄 تحديث</button>
                    </div>
                </div>

                <!-- Rate-limited / Blocked Keys -->
                <div class="bg-slate-900/70 rounded-xl border border-rose-900/40 p-4 space-y-2">
                    <h3 class="text-xs font-bold text-rose-400">🚫 محاولات متكررة / عناوين مقيدة مؤقتاً (Rate Limiter)</h3>
                    <div id="logs-blocked-list" class="flex flex-wrap gap-2 text-xs text-slate-400">لا توجد قيود نشطة</div>
                </div>

                <!-- Stream Logs Table -->
                <div class="bg-slate-950 rounded-xl border border-slate-800 overflow-x-auto max-h-[520px] overflow-y-auto">
                    <table class="w-full text-xs text-right">
                        <thead class="text-slate-400 border-b border-slate-800 sticky top-0 bg-slate-950">
                            <tr>
                                <th class="py-2.5 px-3">الوقت</th>
                                <th class="py-2.5 px-3">المستوى</th>
                                <th class="py-2.5 px-3">القناة</th>
                                <th class="py-2.5 px-3">الرسالة</th>
                            </tr>
                        </thead>
                        <tbody id="logs-audit-body" class="divide-y divide-slate-800/60 font-mono text-[11px] text-slate-300">
                            <tr><td colspan="4" class="py-4 text-center text-slate-500">جاري التحميل...</td></tr>
                        </tbody>
                    </table>
                </div>
            </div>
        </section>

        <!-- TAB 9: P2P DISTRIBUTION & BANDWIDTH SAVINGS -->
        <section id="panel-p2p" class="space-y-6 hidden">
            <div class="glass rounded-2xl border border-cyan-500/20 p-5 space-y-5">
                <div class="flex flex-wrap items-center justify-between gap-3 border-b border-slate-800 pb-4">
                    <div>
                        <h2 class="text-base font-bold text-white flex items-center gap-2">
                            <span>🌐 P2P Distribution</span>
                            <span id="p2p-status-badge" class="text-[11px] px-2.5 py-0.5 rounded-full bg-emerald-500/15 text-emerald-400 border border-emerald-500/30">مفعّل</span>
                        </h2>
                        <p class="text-xs text-slate-400 mt-1">توزيع مقاطع HLS عبر الأقران (WebRTC) لتقليل باندويث الـ VPS مع HTTP Fallback تلقائي وبقاء رابط M3U8 التقليدي فعالاً</p>
                    </div>
                    <div class="flex flex-wrap items-center gap-2">
                        <select id="p2p-period-filter" onchange="loadP2PDistribution()" class="bg-slate-900 border border-slate-700 rounded-xl px-3 py-2 text-xs text-white">
                            <option value="1h">آخر ساعة (1h)</option>
                            <option value="24h" selected>آخر 24 ساعة (24h)</option>
                            <option value="7d">آخر 7 أيام (7d)</option>
                            <option value="all">الكل (All)</option>
                        </select>
                        <select id="p2p-channel-filter" onchange="loadP2PDistribution()" class="bg-slate-900 border border-slate-700 rounded-xl px-3 py-2 text-xs text-white">
                            <option value="">كل القنوات</option>
                        </select>
                        <input type="text" id="p2p-quality-filter" onkeyup="loadP2PDistribution()" placeholder="فلتر الجودة (مثل 720p)" class="bg-slate-900 border border-slate-700 rounded-xl px-3 py-2 text-xs text-white w-36">
                        <button onclick="loadP2PDistribution()" class="px-3.5 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-xs text-white font-semibold transition">🔄 تحديث</button>
                    </div>
                </div>

                <!-- Real-time P2P KPIs -->
                <div class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-6 gap-3">
                    <div class="bg-slate-900/80 border border-slate-800 rounded-xl p-3">
                        <div class="text-[11px] text-slate-400">الأقران المتصلون الآن</div>
                        <div id="p2p-kpi-peers" class="text-xl font-bold text-cyan-400 font-mono mt-1">0</div>
                    </div>
                    <div class="bg-slate-900/80 border border-slate-800 rounded-xl p-3">
                        <div class="text-[11px] text-slate-400">المنقول عبر P2P</div>
                        <div id="p2p-kpi-p2p-bytes" class="text-xl font-bold text-emerald-400 font-mono mt-1">0 MB</div>
                    </div>
                    <div class="bg-slate-900/80 border border-slate-800 rounded-xl p-3">
                        <div class="text-[11px] text-slate-400">المنقول من VPS (HTTP)</div>
                        <div id="p2p-kpi-http-bytes" class="text-xl font-bold text-amber-400 font-mono mt-1">0 MB</div>
                    </div>
                    <div class="bg-slate-900/80 border border-slate-800 rounded-xl p-3">
                        <div class="text-[11px] text-slate-400">نسبة التوفير من الخادم</div>
                        <div id="p2p-kpi-saved" class="text-xl font-bold text-brand-500 font-mono mt-1">غير متاح</div>
                    </div>
                    <div class="bg-slate-900/80 border border-slate-800 rounded-xl p-3">
                        <div class="text-[11px] text-slate-400">مرات الرجوع إلى HTTP</div>
                        <div id="p2p-kpi-fallbacks" class="text-xl font-bold text-orange-400 font-mono mt-1">0</div>
                    </div>
                    <div class="bg-slate-900/80 border border-slate-800 rounded-xl p-3">
                        <div class="text-[11px] text-slate-400">أخطاء الاتصال والمقاطع</div>
                        <div id="p2p-kpi-errors" class="text-xl font-bold text-rose-400 font-mono mt-1">0</div>
                    </div>
                </div>

                <!-- Global P2P Settings -->
                <div class="bg-slate-900/60 border border-slate-800 rounded-2xl p-4 space-y-4">
                    <div class="flex items-center justify-between">
                        <h3 class="text-sm font-bold text-white">⚙️ إعدادات طبقة P2P العامة (قابلة للتعديل)</h3>
                        <label class="flex items-center gap-2 text-xs text-slate-200 cursor-pointer">
                            <input type="checkbox" id="p2p-cfg-enabled" class="w-4 h-4 rounded bg-slate-950 border-slate-700 text-cyan-500">
                            <span>تفعيل P2P للمشغلات المتوافقة</span>
                        </label>
                    </div>
                    <div class="grid grid-cols-1 sm:grid-cols-3 lg:grid-cols-6 gap-3">
                        <div>
                            <label class="block text-[11px] text-slate-400 mb-1">أولوية P2P (%)</label>
                            <input type="number" id="p2p-cfg-priority" min="0" max="100" value="85" class="w-full bg-slate-950 border border-slate-700 rounded-xl px-3 py-2 text-xs text-white font-mono">
                        </div>
                        <div>
                            <label class="block text-[11px] text-slate-400 mb-1">مهلة الأقران (ms)</label>
                            <input type="number" id="p2p-cfg-timeout" min="500" max="30000" value="3500" class="w-full bg-slate-950 border border-slate-700 rounded-xl px-3 py-2 text-xs text-white font-mono">
                        </div>
                        <div>
                            <label class="block text-[11px] text-slate-400 mb-1">أقصى عدد أقران</label>
                            <input type="number" id="p2p-cfg-max-peers" min="1" max="100" value="20" class="w-full bg-slate-950 border border-slate-700 rounded-xl px-3 py-2 text-xs text-white font-mono">
                        </div>
                        <div>
                            <label class="block text-[11px] text-slate-400 mb-1">ذاكرة المقاطع (MB)</label>
                            <input type="number" id="p2p-cfg-cache-mb" min="10" max="1024" value="100" class="w-full bg-slate-950 border border-slate-700 rounded-xl px-3 py-2 text-xs text-white font-mono">
                        </div>
                        <div>
                            <label class="block text-[11px] text-slate-400 mb-1">مدة الاحتفاظ (ثانية)</label>
                            <input type="number" id="p2p-cfg-cache-ttl" min="10" max="3600" value="120" class="w-full bg-slate-950 border border-slate-700 rounded-xl px-3 py-2 text-xs text-white font-mono">
                        </div>
                        <div>
                            <label class="block text-[11px] text-slate-400 mb-1">التشغيل التدريجي (%)</label>
                            <input type="number" id="p2p-cfg-rollout" min="0" max="100" value="100" class="w-full bg-slate-950 border border-slate-700 rounded-xl px-3 py-2 text-xs text-white font-mono">
                        </div>
                    </div>
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                        <div>
                            <label class="block text-[11px] text-slate-400 mb-1">خوادم STUN (مفصولة بفاصلة)</label>
                            <input type="text" id="p2p-cfg-stun" placeholder="stun:stun.l.google.com:19302" class="w-full bg-slate-950 border border-slate-700 rounded-xl px-3 py-2 text-xs text-white font-mono ltr">
                        </div>
                        <div>
                            <label class="block text-[11px] text-slate-400 mb-1">Trackers إضافية اختيارية (يُضاف Tracker السيرفر تلقائياً)</label>
                            <input type="text" id="p2p-cfg-trackers" placeholder="wss://tracker.openwebtorrent.com" class="w-full bg-slate-950 border border-slate-700 rounded-xl px-3 py-2 text-xs text-white font-mono ltr">
                        </div>
                    </div>
                    <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
                        <div>
                            <label class="block text-[11px] text-slate-400 mb-1">TURN Server URL (اختياري)</label>
                            <input type="text" id="p2p-cfg-turn-url" placeholder="turn:turn.example.com:3478" class="w-full bg-slate-950 border border-slate-700 rounded-xl px-3 py-2 text-xs text-white font-mono ltr">
                        </div>
                        <div>
                            <label class="block text-[11px] text-slate-400 mb-1">TURN Username</label>
                            <input type="text" id="p2p-cfg-turn-user" class="w-full bg-slate-950 border border-slate-700 rounded-xl px-3 py-2 text-xs text-white font-mono ltr">
                        </div>
                        <div>
                            <label class="block text-[11px] text-slate-400 mb-1">TURN Password</label>
                            <input type="password" id="p2p-cfg-turn-pass" class="w-full bg-slate-950 border border-slate-700 rounded-xl px-3 py-2 text-xs text-white font-mono ltr">
                        </div>
                    </div>
                    <div class="flex justify-end">
                        <button onclick="saveP2PSettings()" class="px-4 py-2 rounded-xl bg-cyan-600 hover:bg-cyan-500 text-xs font-bold text-white transition">💾 حفظ إعدادات P2P</button>
                    </div>
                </div>

                <!-- Per-Channel P2P Controls & Breakdown -->
                <div class="grid grid-cols-1 lg:grid-cols-2 gap-4">
                    <div class="bg-slate-900/60 border border-slate-800 rounded-2xl p-4">
                        <h3 class="text-sm font-bold text-white mb-3">📺 حالة P2P لكل قناة</h3>
                        <div class="overflow-x-auto">
                            <table class="w-full text-right text-xs">
                                <thead class="text-slate-400 border-b border-slate-800">
                                    <tr>
                                        <th class="py-2 px-2">القناة</th>
                                        <th class="py-2 px-2">P2P</th>
                                        <th class="py-2 px-2">مشغّل P2P</th>
                                    </tr>
                                </thead>
                                <tbody id="p2p-channels-body" class="divide-y divide-slate-800/60 text-slate-200">
                                    <tr><td colspan="3" class="py-4 text-center text-slate-500">جاري التحميل...</td></tr>
                                </tbody>
                            </table>
                        </div>
                    </div>
                    <div class="bg-slate-900/60 border border-slate-800 rounded-2xl p-4">
                        <h3 class="text-sm font-bold text-white mb-3">📊 التفصيل حسب القناة والجودة والفترة</h3>
                        <div class="overflow-x-auto">
                            <table class="w-full text-right text-xs">
                                <thead class="text-slate-400 border-b border-slate-800">
                                    <tr>
                                        <th class="py-2 px-2">القناة</th>
                                        <th class="py-2 px-2">الجودة</th>
                                        <th class="py-2 px-2">الأقران</th>
                                        <th class="py-2 px-2">P2P</th>
                                        <th class="py-2 px-2">HTTP</th>
                                        <th class="py-2 px-2">التوفير</th>
                                    </tr>
                                </thead>
                                <tbody id="p2p-breakdown-body" class="divide-y divide-slate-800/60 font-mono text-[11px] text-slate-200">
                                    <tr><td colspan="6" class="py-4 text-center text-slate-500">لا توجد بيانات بعد</td></tr>
                                </tbody>
                            </table>
                        </div>
                    </div>
                </div>
            </div>
        </section>

    </main>

    <!-- ==================== MODALS ==================== -->

    <!-- Add/Edit Channel Modal -->
    <div id="modal-channel" class="fixed inset-0 z-50 bg-black/70 backdrop-blur-sm hidden items-center justify-center p-4">
        <div class="glass max-w-2xl w-full max-h-[92vh] overflow-y-auto rounded-2xl border border-slate-800 p-6 shadow-2xl space-y-4">
            <div class="flex items-center justify-between border-b border-slate-800 pb-3">
                <h3 class="text-base font-bold text-white flex items-center gap-2" id="modal-channel-title">
                    <span class="w-2.5 h-2.5 rounded-full bg-brand-500"></span>
                    <span id="modal-channel-title-text" data-i18n="modal_add_title">إضافة قناة جديدة ومتقدمة</span>
                </h3>
                <button onclick="closeModal('modal-channel')" class="text-slate-400 hover:text-white text-lg font-bold">&times;</button>
            </div>
            <form onsubmit="saveChannel(event)" class="space-y-4">
                <input type="hidden" id="channel-id">

                <!-- Basic Channel Info -->
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                    <div>
                        <label class="block text-xs font-semibold text-slate-300 mb-1" data-i18n="channel_name">اسم القناة</label>
                        <input type="text" id="channel-name" required placeholder="مثال: beIN Sports 1 HD" class="w-full bg-slate-900 border border-slate-700/80 rounded-xl px-4 py-2 text-sm text-white focus:outline-none focus:border-brand-500">
                    </div>
                    <div>
                        <label class="block text-xs font-semibold text-slate-300 mb-1" data-i18n="channel_slug">معرف البث (Slug)</label>
                        <input type="text" id="channel-slug" required placeholder="مثال: bein_sports_1" pattern="[a-zA-Z0-9_-]+" class="w-full bg-slate-900 border border-slate-700/80 rounded-xl px-4 py-2 text-sm text-white focus:outline-none focus:border-brand-500">
                        <p class="text-[10px] text-slate-500 mt-1" data-i18n="slug_hint">أحرف إنجليزية وأرقام وشرطات فقط بدون مسافات</p>
                    </div>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
                    <div>
                        <label class="block text-xs font-semibold text-slate-300 mb-1">التصنيف (Category)</label>
                        <input type="text" id="channel-category" placeholder="عام / رياضة / أخبار" value="عام" class="w-full bg-slate-900 border border-slate-700/80 rounded-xl px-3 py-2 text-xs text-white focus:outline-none focus:border-brand-500">
                    </div>
                    <div>
                        <label class="block text-xs font-semibold text-slate-300 mb-1">معرف EPG (اختياري)</label>
                        <input type="text" id="channel-epg-id" placeholder="اتركه فارغاً لاستخدام Slug" class="w-full bg-slate-900 border border-slate-700/80 rounded-xl px-3 py-2 text-xs font-mono text-white focus:outline-none focus:border-brand-500">
                    </div>
                    <div>
                        <label class="block text-xs font-semibold text-slate-300 mb-1">الترتيب (Sort Order)</label>
                        <input type="number" id="channel-sort-order" value="0" class="w-full bg-slate-900 border border-slate-700/80 rounded-xl px-3 py-2 text-xs font-mono text-white focus:outline-none focus:border-brand-500">
                    </div>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-4 gap-3">
                    <div class="sm:col-span-2">
                        <div class="flex items-center justify-between mb-1">
                            <label class="block text-xs font-semibold text-slate-300" data-i18n="channel_source">رابط المصدر الأساسي (Source Stream URL)</label>
                            <button type="button" id="btn-probe-source" onclick="probeChannelSource()" class="px-2 py-0.5 rounded bg-cyan-500/15 hover:bg-cyan-500/25 text-cyan-300 border border-cyan-500/30 text-[10px] font-bold transition">🔍 فحص جودة المصدر</button>
                        </div>
                        <input type="text" id="channel-source" required placeholder="http://... / rtsp://... / rtmp://... / https://.../stream.mpd" class="w-full bg-slate-900 border border-slate-700/80 rounded-xl px-4 py-2 text-sm text-white focus:outline-none focus:border-brand-500">
                        <p class="text-[10px] text-emerald-400 mt-1" data-i18n="source_protected_hint">🔒 يتم حماية هذا الرابط بالكامل ولن يظهر للمشاهدين نهائياً</p>
                    </div>
                    <div>
                        <label class="block text-xs font-semibold text-slate-300 mb-1">صيغة الرابط (Format)</label>
                        <select id="channel-source-format" class="w-full bg-slate-900 border border-slate-700/80 rounded-xl px-3 py-2 text-sm text-white focus:outline-none focus:border-brand-500">
                            <option value="auto" selected>تلقائي (Auto - كل الصيغ)</option>
                            <option value="hls">HLS (.m3u8)</option>
                            <option value="mpegts">MPEG-TS (.ts)</option>
                            <option value="dash">MPEG-DASH (.mpd + DRM)</option>
                            <option value="flv">FLV / HTTP-FLV</option>
                            <option value="mp4">MP4 / MKV</option>
                            <option value="rtmp">RTMP / RTMPS</option>
                            <option value="rtsp">RTSP</option>
                        </select>
                    </div>
                    <div>
                        <label class="block text-xs font-semibold text-slate-300 mb-1">سحب جودة المصدر (ABR)</label>
                        <select id="channel-source-quality-policy" class="w-full bg-slate-900 border border-slate-700/80 rounded-xl px-3 py-2 text-sm text-white focus:outline-none focus:border-brand-500">
                            <option value="highest" selected>أعلى جودة تلقائياً (1080p/4K)</option>
                            <option value="1080">تفضيل 1080p Full HD</option>
                            <option value="720">تفضيل 720p HD</option>
                            <option value="480">تفضيل 480p SD</option>
                            <option value="lowest">أقل جودة متوفرة</option>
                            <option value="first">المسار الأول (0:v:0)</option>
                        </select>
                    </div>
                </div>
                <div id="channel-probe-result" class="hidden p-2.5 rounded-xl bg-cyan-950/30 border border-cyan-500/30 text-[11px] font-mono text-cyan-200"></div>

                <!-- MPD & DRM ClearKey / Widevine CENC Decryption (Requirement 4) -->
                <div class="p-3 bg-amber-950/20 rounded-xl border border-amber-500/30 space-y-2">
                    <div class="flex items-center justify-between">
                        <label class="text-xs font-bold text-amber-400 flex items-center gap-1.5">
                            <svg class="w-4 h-4 text-amber-400" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 15v2m-6 4h12a2 2 0 002-2v-6a2 2 0 00-2-2H6a2 2 0 00-2 2v6a2 2 0 002 2zm10-10V7a4 4 0 00-8 0v4h8z"/></svg>
                            <span>🔐 فك تشفير MPD / ClearKey / Widevine CENC</span>
                        </label>
                        <span class="text-[10px] px-2 py-0.5 rounded bg-amber-500/20 text-amber-300 font-mono">DASH & MPD</span>
                    </div>
                    <input type="text" id="channel-drm-clearkey" placeholder="مثال: KID:KEY (e3d23bf...:98d5c90...) أو مفتاح HEX مباشر" class="w-full bg-slate-900 border border-amber-500/40 rounded-xl px-3 py-2 text-xs font-mono text-amber-200 placeholder-slate-500 focus:outline-none focus:border-amber-400">
                    <p class="text-[10px] text-slate-400">يدعم تشغيل روابط DASH MPD المشفرة بمفاتيح ClearKey أو CENC Widevine بصيغة <code>KID:KEY</code> أو المفتاح السداسي.</p>
                </div>

                <!-- HTTP Request Headers & Bypass Protection (Requirement 2) -->
                <div class="p-3 bg-blue-950/20 rounded-xl border border-blue-500/30 space-y-3">
                    <div class="flex items-center justify-between">
                        <label class="text-xs font-bold text-blue-400 flex items-center gap-1.5">
                            <svg class="w-4 h-4 text-blue-400" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z"/></svg>
                            <span>🌐 ترويسات الطلب وتخطي حماية المصدر (HTTP Headers & Token Bypass)</span>
                        </label>
                        <span class="text-[10px] px-2 py-0.5 rounded bg-blue-500/20 text-blue-300 font-mono">Bypass 403 / Tokens</span>
                    </div>
                    <p class="text-[10px] text-slate-400">إذا كان رابط المصدر محمي أو يتطلب هيدرز خاصة للاتصال به، املأ الحقول أدناه ليتصل السيرفر بالبث بنجاح:</p>

                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-2">
                        <div>
                            <label class="block text-[11px] font-semibold text-slate-300 mb-1">User-Agent</label>
                            <input type="text" id="channel-user-agent" placeholder="مثال: Mozilla/5.0... أو VLC/3.0.18" class="w-full bg-slate-900 border border-slate-700 rounded-lg px-3 py-1.5 text-xs text-white placeholder-slate-600 focus:outline-none focus:border-blue-400 font-mono">
                        </div>
                        <div>
                            <label class="block text-[11px] font-semibold text-slate-300 mb-1">Referer (Refferer)</label>
                            <input type="text" id="channel-referer" placeholder="مثال: https://live-stream-domain.com/" class="w-full bg-slate-900 border border-slate-700 rounded-lg px-3 py-1.5 text-xs text-white placeholder-slate-600 focus:outline-none focus:border-blue-400 font-mono">
                        </div>
                        <div>
                            <label class="block text-[11px] font-semibold text-slate-300 mb-1">Origin</label>
                            <input type="text" id="channel-origin" placeholder="مثال: https://live-stream-domain.com" class="w-full bg-slate-900 border border-slate-700 rounded-lg px-3 py-1.5 text-xs text-white placeholder-slate-600 focus:outline-none focus:border-blue-400 font-mono">
                        </div>
                        <div>
                            <label class="block text-[11px] font-semibold text-slate-300 mb-1">Cookie</label>
                            <input type="text" id="channel-cookie" placeholder="مثال: token=xyz; session=123" class="w-full bg-slate-900 border border-slate-700 rounded-lg px-3 py-1.5 text-xs text-white placeholder-slate-600 focus:outline-none focus:border-blue-400 font-mono">
                        </div>
                    </div>

                    <!-- Dynamic Custom Headers (Key & Value) -->
                    <div class="pt-2 border-t border-slate-800/80 space-y-2">
                        <div class="flex items-center justify-between">
                            <span class="text-[11px] font-semibold text-blue-300">ترويسات مخصصة إضافية (Custom Headers - Key & Value):</span>
                            <button type="button" onclick="addCustomHeaderRow()" class="px-2.5 py-1 bg-blue-600/20 hover:bg-blue-600/30 text-blue-300 border border-blue-500/30 rounded-lg text-[10px] font-bold transition flex items-center gap-1">
                                <span>+ إضافة Header مخصص</span>
                            </button>
                        </div>
                        <div id="custom-headers-container" class="space-y-1.5">
                            <!-- Rows added dynamically -->
                        </div>
                    </div>
                </div>

                <!-- Fallback Source URL (Requirement 12) -->
                <div>
                    <label class="block text-xs font-semibold text-purple-300 mb-1">🔄 رابط المصدر الاحتياطي (Fallback Source URL - اختياري)</label>
                    <input type="text" id="channel-fallback-source" placeholder="رابط بديل يبث تلقائياً عند انتهاء المباريات المجدولة أو انقطاع المصدر الأساسي" class="w-full bg-slate-900 border border-slate-700/80 rounded-xl px-4 py-2 text-sm text-white focus:outline-none focus:border-purple-500">
                    <p class="text-[10px] text-slate-500 mt-1">اختياري: لتشغيل قناة ترويجية أو شاشة توقف أو بث بديل تلقائياً عند عدم وجود أحداث مجدولة</p>
                </div>

                <!-- Quality & Transcoding -->
                <div class="space-y-2">
                    <div>
                        <label class="block text-xs font-semibold text-slate-300 mb-1" data-i18n="channel_mode">وضع المعالجة ودقة الفيديو</label>
                        <select id="channel-mode" onchange="handleTranscodeModeChange(this.value)" class="w-full bg-slate-900 border border-slate-700/80 rounded-xl px-4 py-2 text-sm text-white focus:outline-none focus:border-brand-500">
                            <option value="copy" data-i18n="opt_copy">Passthrough (نسخ مباشر فائق السرعة 1:1 بنفس الجودة الأصلية - 0% معالج)</option>
                            <option value="original">Original Quality H.264 (إعادة ترميز مع الحفاظ على الدقة الأصلية 1080p/4K بدون تصغير لـ 720p)</option>
                            <option value="smart">Smart Universal 720p (تحويل وتصغير إلى 720p H.264 فقط)</option>
                            <option value="multi" data-i18n="opt_multi">Multi-Quality ABR (بث متعدد الجودات متكيف: اختر الجودات بالأسفل)</option>
                            <option value="144p">144p (256x144) - استهلاك فائق الانخفاض (200 Kbps)</option>
                            <option value="160p">160p (284x160) - منخفض جداً (250 Kbps)</option>
                            <option value="240p">240p (426x240) - منخفض للإنترنت الضعيف (400 Kbps)</option>
                            <option value="320p">320p (568x320) - أجهزة الموبايل (500 Kbps)</option>
                            <option value="360p">360p (640x360) - قياسي موبايل (650 Kbps)</option>
                            <option value="480p">480p (854x480) - دقة قياسية SD (1200 Kbps)</option>
                            <option value="576p">576p (1024x576) - دقة PAL عريضة (1600 Kbps)</option>
                            <option value="616p">616p (1096x616) - دقة متوسطة محسنة (1900 Kbps)</option>
                            <option value="720p">720p (1280x720) - عالي الدقة HD (2500 Kbps)</option>
                            <option value="868p">868p (1544x868) - عالي الدقة بلس (3200 Kbps)</option>
                            <option value="900p">900p (1600x900) - دقة HD+ (3800 Kbps)</option>
                            <option value="1080p">1080p (1920x1080) - عالي الدقة بالكامل Full HD (4500 Kbps)</option>
                            <option value="1920p">1920p (1920x1080) - Full HD 1920 (4500 Kbps)</option>
                            <option value="2160p">2160p (3840x2160) - فائق الدقة 4K Ultra HD (10000 Kbps)</option>
                        </select>
                    </div>

                    <!-- Multi-Quality Dynamic Selection Box (Requirement 1) -->
                    <div id="multi-profiles-box" class="hidden p-3 bg-slate-950 rounded-xl border border-emerald-500/30 space-y-2">
                        <label class="block text-xs font-bold text-emerald-400">🎯 اختر الجودات المراد تضمينها في البث المتعدد (Dynamic Multi-ABR):</label>
                        <div class="grid grid-cols-2 sm:grid-cols-4 gap-2 text-xs">
                            <label class="flex items-center gap-1.5 text-slate-300"><input type="checkbox" name="multi_profile" value="1080p" class="rounded bg-slate-900 text-emerald-500"> 1080p FHD</label>
                            <label class="flex items-center gap-1.5 text-slate-300"><input type="checkbox" name="multi_profile" value="900p" class="rounded bg-slate-900 text-emerald-500"> 900p HD+</label>
                            <label class="flex items-center gap-1.5 text-slate-300"><input type="checkbox" name="multi_profile" value="868p" class="rounded bg-slate-900 text-emerald-500"> 868p Plus</label>
                            <label class="flex items-center gap-1.5 text-slate-300"><input type="checkbox" name="multi_profile" value="720p" checked class="rounded bg-slate-900 text-emerald-500"> 720p HD</label>
                            <label class="flex items-center gap-1.5 text-slate-300"><input type="checkbox" name="multi_profile" value="616p" class="rounded bg-slate-900 text-emerald-500"> 616p Enh</label>
                            <label class="flex items-center gap-1.5 text-slate-300"><input type="checkbox" name="multi_profile" value="576p" class="rounded bg-slate-900 text-emerald-500"> 576p PAL</label>
                            <label class="flex items-center gap-1.5 text-slate-300"><input type="checkbox" name="multi_profile" value="480p" checked class="rounded bg-slate-900 text-emerald-500"> 480p SD</label>
                            <label class="flex items-center gap-1.5 text-slate-300"><input type="checkbox" name="multi_profile" value="360p" checked class="rounded bg-slate-900 text-emerald-500"> 360p Mob</label>
                            <label class="flex items-center gap-1.5 text-slate-300"><input type="checkbox" name="multi_profile" value="320p" class="rounded bg-slate-900 text-emerald-500"> 320p Low</label>
                            <label class="flex items-center gap-1.5 text-slate-300"><input type="checkbox" name="multi_profile" value="240p" class="rounded bg-slate-900 text-emerald-500"> 240p Min</label>
                            <label class="flex items-center gap-1.5 text-slate-300"><input type="checkbox" name="multi_profile" value="160p" class="rounded bg-slate-900 text-emerald-500"> 160p VLow</label>
                            <label class="flex items-center gap-1.5 text-slate-300"><input type="checkbox" name="multi_profile" value="144p" class="rounded bg-slate-900 text-emerald-500"> 144p Ultra</label>
                        </div>
                    </div>

                    <!-- Custom Dimensions & Aspect Ratio Box (تعديل الأبعاد ونسبة العرض) -->
                    <div class="p-3 bg-slate-900/90 rounded-xl border border-indigo-500/30 space-y-2.5">
                        <div class="flex items-center justify-between">
                            <label class="flex items-center gap-1.5 text-xs font-bold text-indigo-300">
                                <span>📐 تعديل الأبعاد ونسبة العرض (Custom Resolution & Aspect Ratio)</span>
                            </label>
                            <span id="channel-dim-badge" class="text-[10px] text-indigo-400 font-mono bg-indigo-500/10 px-2 py-0.5 rounded border border-indigo-500/30">تلقائي من وضع المعالجة</span>
                        </div>
                        <div class="grid grid-cols-1 sm:grid-cols-3 gap-2">
                            <div>
                                <label class="text-[10px] text-slate-400 block mb-0.5">العرض (Width بالبكسل)</label>
                                <input type="number" id="channel-custom-width" placeholder="مثال: 1920 أو 1080" class="w-full bg-slate-950 border border-slate-700 rounded-lg px-2.5 py-1 text-xs text-white font-mono focus:outline-none focus:border-indigo-400" oninput="updateDimBadge()">
                            </div>
                            <div>
                                <label class="text-[10px] text-slate-400 block mb-0.5">الارتفاع (Height بالبكسل)</label>
                                <input type="number" id="channel-custom-height" placeholder="مثال: 1080 أو 1920" class="w-full bg-slate-950 border border-slate-700 rounded-lg px-2.5 py-1 text-xs text-white font-mono focus:outline-none focus:border-indigo-400" oninput="updateDimBadge()">
                            </div>
                            <div>
                                <label class="text-[10px] text-slate-400 block mb-0.5">طريقة ملء الشاشة (Aspect Ratio)</label>
                                <select id="channel-aspect-ratio" class="w-full bg-slate-950 border border-slate-700 rounded-lg px-2 py-1 text-xs text-white focus:outline-none focus:border-indigo-400">
                                    <option value="pad">المحافظة على التناسب مع حواف سوداء (Letterbox/Pillarbox)</option>
                                    <option value="stretch">تمديد لملء الشاشة بالكامل (Stretch)</option>
                                    <option value="crop">قص الأطراف لملء الشاشة بالكامل (Crop & Zoom)</option>
                                    <option value="16_9">فرض أبعاد 16:9 شاشة عريضة</option>
                                    <option value="9_16">فرض أبعاد 9:16 فيديو طولي (Reels / TikTok / Mobile)</option>
                                    <option value="4_3">فرض أبعاد 4:3 كلاسيكي</option>
                                </select>
                            </div>
                        </div>
                        <!-- Quick Dimensions Presets -->
                        <div class="flex flex-wrap items-center gap-1.5 pt-1 text-[10px]">
                            <span class="text-slate-400">نماذج سريعة:</span>
                            <button type="button" onclick="setDimensionsInput(1920, 1080, 'pad')" class="px-2 py-0.5 bg-slate-800 hover:bg-indigo-600/30 text-slate-300 rounded border border-slate-700">1920x1080 (16:9)</button>
                            <button type="button" onclick="setDimensionsInput(1280, 720, 'pad')" class="px-2 py-0.5 bg-slate-800 hover:bg-indigo-600/30 text-slate-300 rounded border border-slate-700">1280x720 (HD)</button>
                            <button type="button" onclick="setDimensionsInput(854, 480, 'pad')" class="px-2 py-0.5 bg-slate-800 hover:bg-indigo-600/30 text-slate-300 rounded border border-slate-700">854x480 (SD)</button>
                            <button type="button" onclick="setDimensionsInput(1080, 1920, '9_16')" class="px-2 py-0.5 bg-pink-900/30 hover:bg-pink-800/50 text-pink-300 rounded border border-pink-700/50">📱 1080x1920 (طولي TikTok/Reels)</button>
                            <button type="button" onclick="setDimensionsInput(720, 1280, '9_16')" class="px-2 py-0.5 bg-pink-900/30 hover:bg-pink-800/50 text-pink-300 rounded border border-pink-700/50">📱 720x1280 (طولي)</button>
                            <button type="button" onclick="setDimensionsInput('', '', 'pad')" class="px-2 py-0.5 bg-slate-800 hover:bg-slate-700 text-slate-400 rounded border border-slate-700">تلقائي (حسب وضع المعالجة)</button>
                        </div>
                    </div>

                    <!-- Buffer Customization & Ultra-Buffer (Requirement 5, 6, 11 & Manual buffer) -->
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                        <div class="p-3 bg-slate-900/90 rounded-xl border border-slate-700/80">
                            <div class="flex items-center justify-between mb-1">
                                <label class="block text-xs font-semibold text-cyan-300">⏱️ حجم البافر اليدوي (Buffer Size)</label>
                                <span class="text-[10px] text-cyan-400 font-mono" id="channel-buffer-hint">30 ثانية</span>
                            </div>
                            <div class="flex items-center gap-2">
                                <input type="number" id="channel-buffer-duration" min="3" max="600" value="30" class="w-24 bg-slate-950 border border-slate-700 rounded-lg px-2.5 py-1 text-xs text-white text-center font-mono focus:outline-none focus:border-cyan-400" oninput="const h=document.getElementById('channel-buffer-hint'); if(h) h.innerText=this.value+' ثانية';">
                                <span class="text-xs text-slate-400">ثانية</span>
                                <div class="flex flex-wrap gap-1 mr-auto">
                                    <button type="button" onclick="setBufferDurationInput(15)" class="px-2 py-0.5 bg-slate-800 hover:bg-slate-700 text-[10px] text-slate-300 rounded border border-slate-700">15ث</button>
                                    <button type="button" onclick="setBufferDurationInput(30)" class="px-2 py-0.5 bg-slate-800 hover:bg-slate-700 text-[10px] text-slate-300 rounded border border-slate-700">30ث</button>
                                    <button type="button" onclick="setBufferDurationInput(60)" class="px-2 py-0.5 bg-slate-800 hover:bg-slate-700 text-[10px] text-slate-300 rounded border border-slate-700">60ث</button>
                                    <button type="button" onclick="setBufferDurationInput(120)" class="px-2 py-0.5 bg-slate-800 hover:bg-slate-700 text-[10px] text-slate-300 rounded border border-slate-700">120ث</button>
                                </div>
                            </div>
                            <p class="text-[10px] text-slate-400 mt-1.5">يمكنك كتابة رقم البافر يدوياً بالثواني لمنع التقطيع وتكرار البث</p>
                        </div>
                        <div class="p-3 bg-emerald-950/20 rounded-xl border border-emerald-500/30 flex items-center justify-between">
                            <div>
                                <label for="channel-ultra-buffer" class="text-xs font-bold text-emerald-400 flex items-center gap-1.5 cursor-pointer">
                                    <span>⚡ وضع التخزين الفائق ضد التقطيع</span>
                                </label>
                                <p class="text-[10px] text-slate-400 mt-0.5">يحافظ على بقاء السجمنتات بالذاكرة لمنع انقطاع المشاهدة</p>
                            </div>
                            <input type="checkbox" id="channel-ultra-buffer" class="w-5 h-5 rounded bg-slate-900 border-slate-700 text-emerald-500 focus:ring-0 cursor-pointer">
                        </div>
                        <div class="p-3 bg-cyan-950/20 rounded-xl border border-cyan-500/30 space-y-2">
                            <div class="flex items-center justify-between">
                                <div>
                                    <label for="channel-p2p-enabled" class="text-xs font-bold text-cyan-400 flex items-center gap-1.5 cursor-pointer">
                                        <span>🌐 توزيع P2P لهذه القناة</span>
                                    </label>
                                    <p class="text-[10px] text-slate-400 mt-0.5">يعمل في المشغل المتوافق مع بقاء رابط M3U8 التقليدي كما هو</p>
                                </div>
                                <input type="checkbox" id="channel-p2p-enabled" checked class="w-5 h-5 rounded bg-slate-900 border-slate-700 text-cyan-500 focus:ring-0 cursor-pointer">
                            </div>
                            <div class="grid grid-cols-3 gap-2 pt-1">
                                <div>
                                    <label class="block text-[10px] text-slate-400 mb-0.5">مهلة الأقران (ms)</label>
                                    <input type="number" id="channel-p2p-timeout" min="500" max="30000" placeholder="افتراضي" class="w-full bg-slate-950 border border-slate-700 rounded-lg px-2 py-1 text-[11px] text-white font-mono">
                                </div>
                                <div>
                                    <label class="block text-[10px] text-slate-400 mb-0.5">أقصى أقران</label>
                                    <input type="number" id="channel-p2p-max-peers" min="1" max="100" placeholder="افتراضي" class="w-full bg-slate-950 border border-slate-700 rounded-lg px-2 py-1 text-[11px] text-white font-mono">
                                </div>
                                <div>
                                    <label class="block text-[10px] text-slate-400 mb-0.5">نسبة التشغيل %</label>
                                    <input type="number" id="channel-p2p-rollout" min="0" max="100" placeholder="افتراضي" class="w-full bg-slate-950 border border-slate-700 rounded-lg px-2 py-1 text-[11px] text-white font-mono">
                                </div>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Audio Codec & Voice Modulation (Requirement 7) -->
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                    <div>
                        <label class="block text-xs font-semibold text-slate-300 mb-1">🔊 ترميز الصوت (Audio Codec)</label>
                        <select id="channel-audio-codec" class="w-full bg-slate-900 border border-slate-700/80 rounded-xl px-3 py-2 text-xs text-white">
                            <option value="aac" selected>AAC (الموصى به - Universal Stereo 128k)</option>
                            <option value="mp2">MP2 / MP2A (MPEG-2 لأجهزة الاستقبال والشاشات)</option>
                            <option value="mp3">MP3 (MPEG Audio Layer 3)</option>
                            <option value="ac3">AC3 (Dolby Digital Audio)</option>
                            <option value="opus">Opus (تأخير منخفض فائق)</option>
                            <option value="copy">Direct Copy (نسخ بدون إعادة ضغط)</option>
                        </select>
                    </div>
                    <div>
                        <label class="block text-xs font-semibold text-indigo-400 mb-1">🎙️ تعديل صوت البث (Voice FX)</label>
                        <select id="channel-voice-effect" class="w-full bg-slate-900 border border-slate-700/80 rounded-xl px-3 py-2 text-xs text-white">
                            <option value="none" selected>الصوت الأصلي بدون تعديل</option>
                            <option value="robot">🤖 صوت روبوت (Robot Voice)</option>
                            <option value="woman">👩 صوت امرأة (Woman Pitch)</option>
                            <option value="man">👨 صوت رجل عميق (Man Deep)</option>
                            <option value="child">👶 صوت طفل (Child High)</option>
                            <option value="chipmunk">🐿️ صوت سنجاب (Chipmunk)</option>
                            <option value="astronaut">🚀 رائد فضاء / لاسلكي (Astronaut Radio)</option>
                            <option value="echo">📢 مكرر صوت وصدى (Echo Reverb)</option>
                            <option value="megaphone">📣 مكبر صوت ملاعب (Megaphone)</option>
                            <option value="deep_bass">🔊 صوت ثخين وضخم (Heavy Bass Boost)</option>
                            <option value="radio_news">🎙️ معلق إذاعي / استوديو (Studio Clarity)</option>
                        </select>
                    </div>
                </div>

                <!-- Color Enhancement (Requirement 6) -->
                <div class="p-3 bg-slate-900/60 rounded-xl border border-slate-800 space-y-1">
                    <label class="block text-xs font-semibold text-cyan-300">🎨 تحسين وتجميل ألوان البث (كأن الـ 1080p هو 4K Ultra HD)</label>
                    <select id="channel-color-enhancement" class="w-full bg-slate-950 border border-slate-700/80 rounded-xl px-3 py-1.5 text-xs text-white">
                        <option value="none" selected>عادي (بدون فلاتر ألوان)</option>
                        <option value="vibrant_4k">✨ ألوان سينمائية مشبعة وتوضيح فائق كأنه 4K (Ultra 4K Sharpness & Vibrance)</option>
                        <option value="deep_contrast">🎬 تغميق وتباين احترافي سينمائي (Deep Cinema Contrast)</option>
                        <option value="hdr_pop">🌈 نمط ألوان HDR حيوية ومشرقة (HDR Dynamic Range Pop)</option>
                        <option value="sports_boost">⚽ نمط مباريات ورياضة فائق الحدة والوضوح (Sports Crisp Sharpness)</option>
                    </select>
                    <p class="text-[10px] text-slate-500">يعالج تباين الألوان والحدة بفلتر Unsharp لتصبح التفاصيل فائقة النقاء كبث 4K الأصلي</p>
                </div>

                <!-- Delogo & Blur with Visual Studio Button (Requirement 4 & 5 & 8) -->
                <div class="p-3 bg-slate-900/60 rounded-xl border border-slate-800 space-y-3">
                    <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2">
                        <label class="block text-xs font-semibold text-rose-300">🧼 إزالة الشعار (Delogo) والتمويه الضبابي (Blur Box)</label>
                        <button type="button" onclick="openVisualStudio()" class="inline-flex items-center justify-center gap-1.5 px-3 py-1.5 rounded-lg bg-gradient-to-r from-rose-600 to-indigo-600 hover:from-rose-500 hover:to-indigo-500 text-white text-xs font-bold shadow transition">
                            <span>🎯 الاستوديو المرئي (حدد المكان على الفيديو مباشرة)</span>
                        </button>
                    </div>
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                        <!-- Delogo Box -->
                        <div class="p-2.5 bg-slate-950 rounded-xl border border-slate-800 space-y-2">
                            <div class="flex items-center justify-between">
                                <label class="flex items-center gap-1.5 text-xs font-semibold text-rose-300 cursor-pointer">
                                    <input type="checkbox" id="channel-enable-delogo" class="rounded bg-slate-900 text-rose-600">
                                    <span>إزالة شعار وتعبئة ذكية (Smart Inpaint)</span>
                                </label>
                                <button type="button" onclick="openVisualStudioFor('delogo')" class="text-[10px] text-rose-400 hover:text-rose-300 bg-rose-500/10 hover:bg-rose-500/20 px-2 py-0.5 rounded border border-rose-500/30">
                                    🎯 استوديو التحديد
                                </button>
                            </div>
                            <div class="grid grid-cols-4 gap-1 text-[11px]">
                                <div><label class="text-[10px] text-slate-400">X (أفقي)</label><input type="number" id="channel-delogo-x" value="2" min="2" class="w-full bg-slate-900 border border-slate-700 rounded px-1.5 py-0.5 text-white"></div>
                                <div><label class="text-[10px] text-slate-400">Y (رأسي)</label><input type="number" id="channel-delogo-y" value="2" min="2" class="w-full bg-slate-900 border border-slate-700 rounded px-1.5 py-0.5 text-white"></div>
                                <div><label class="text-[10px] text-slate-400">العرض W</label><input type="number" id="channel-delogo-w" value="140" min="10" class="w-full bg-slate-900 border border-slate-700 rounded px-1.5 py-0.5 text-white"></div>
                                <div><label class="text-[10px] text-slate-400">الارتفاع H</label><input type="number" id="channel-delogo-h" value="60" min="10" class="w-full bg-slate-900 border border-slate-700 rounded px-1.5 py-0.5 text-white"></div>
                            </div>
                        </div>
                        <!-- Blur Box -->
                        <div class="p-2.5 bg-slate-950 rounded-xl border border-slate-800 space-y-2">
                            <label class="flex items-center gap-1.5 text-xs font-semibold text-slate-200 cursor-pointer">
                                <input type="checkbox" id="channel-enable-blur" class="rounded bg-slate-900 text-indigo-600">
                                <span>تمويه ضبابي لمساحة (Blur Box)</span>
                            </label>
                            <div class="grid grid-cols-5 gap-1 text-[11px]">
                                <div><label class="text-[10px] text-slate-400">X</label><input type="number" id="channel-blur-x" value="0" class="w-full bg-slate-900 border border-slate-700 rounded px-1.5 py-0.5 text-white"></div>
                                <div><label class="text-[10px] text-slate-400">Y</label><input type="number" id="channel-blur-y" value="0" class="w-full bg-slate-900 border border-slate-700 rounded px-1.5 py-0.5 text-white"></div>
                                <div><label class="text-[10px] text-slate-400">W</label><input type="number" id="channel-blur-w" value="120" class="w-full bg-slate-900 border border-slate-700 rounded px-1.5 py-0.5 text-white"></div>
                                <div><label class="text-[10px] text-slate-400">H</label><input type="number" id="channel-blur-h" value="60" class="w-full bg-slate-900 border border-slate-700 rounded px-1.5 py-0.5 text-white"></div>
                                <div><label class="text-[10px] text-slate-400">القوة</label><input type="number" id="channel-blur-power" value="10" min="1" max="50" class="w-full bg-slate-900 border border-slate-700 rounded px-1.5 py-0.5 text-white"></div>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- LOGO OVERLAY SECTION (GIF / Video / Image - Requirement 10) -->
                <div class="p-3 bg-slate-900/60 rounded-xl border border-slate-800 space-y-2">
                    <div class="flex items-center justify-between">
                        <label class="block text-xs font-semibold text-slate-300">🖼️ شعار القناة / صورة متحركة GIF / فيديو (Logo Overlay)</label>
                        <span id="logo-preview-badge" class="hidden text-[10px] text-emerald-400 bg-emerald-500/10 px-2 py-0.5 rounded border border-emerald-500/30">✓ تم تفعيل الشعار</span>
                    </div>
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                        <div class="space-y-2">
                            <input type="text" id="channel-logo" oninput="handleLogoInput(this.value)" placeholder="رابط صورة PNG أو GIF متحرك أو فيديو MP4" class="w-full bg-slate-950 border border-slate-700/80 rounded-xl px-3 py-1.5 text-xs text-white focus:outline-none focus:border-brand-500">
                            <div class="flex items-center gap-2">
                                <label class="cursor-pointer inline-flex items-center gap-1.5 px-2.5 py-1 rounded-lg bg-slate-800 hover:bg-slate-700 text-slate-300 text-[11px] font-medium border border-slate-700 transition">
                                    📁 رفع ملف (صورة / GIF / فيديو)
                                    <input type="file" id="logo-file-input" class="hidden" accept="image/*,video/*" onchange="uploadLogoFile(this)">
                                </label>
                                <button type="button" onclick="downloadAndTestLogo()" class="inline-flex items-center gap-1 px-2.5 py-1 rounded-lg bg-blue-600/20 hover:bg-blue-600/30 text-blue-300 text-[11px] font-medium border border-blue-500/30 transition">
                                    ⬇️ فحص وتثبيت
                                </button>
                            </div>
                            <div id="logo-preview-box" class="hidden items-center gap-2 p-1.5 bg-slate-950 rounded-lg border border-slate-800">
                                <img id="logo-preview-img" src="" class="w-8 h-8 object-contain rounded bg-slate-900 border border-slate-700" alt="شعار">
                                <span class="text-[10px] text-slate-300">معاينة الشعار / الفيديو</span>
                            </div>
                        </div>
                        <div>
                            <input type="hidden" id="channel-logo-x">
                            <input type="hidden" id="channel-logo-y">
                            <input type="hidden" id="channel-logo-w">
                            <input type="hidden" id="channel-logo-h">
                            <select id="channel-logo-mode" class="w-full bg-slate-950 border border-slate-700/80 rounded-xl px-3 py-1.5 text-xs text-white focus:outline-none focus:border-brand-500">
                                <option value="none">بدون شعار (No Logo)</option>
                                <option value="fullscreen">ملء الشاشة بالكامل (Full Screen)</option>
                                <option value="center">في وسط الشاشة (Centered)</option>
                                <option value="top_right">أعلى اليمين (Top Right)</option>
                                <option value="top_left">أعلى اليسار (Top Left)</option>
                                <option value="bottom_right">أسفل اليمين (Bottom Right)</option>
                                <option value="bottom_left">أسفل اليسار (Bottom Left)</option>
                                <option value="custom">🎯 موضع مخصص (بالاستوديو المرئي)</option>
                            </select>
                            <p class="text-[10px] text-slate-500 mt-1.5">يدعم PNG الشفاف وGIF المتحرك ومقاطع الفيديو متكررة العرض</p>
                            <button type="button" onclick="openVisualStudioFor('logo')" class="mt-2 w-full inline-flex items-center justify-center gap-1.5 px-3 py-1.5 rounded-lg bg-cyan-600/20 hover:bg-cyan-600/30 text-cyan-300 text-xs font-semibold border border-cyan-500/30 transition">
                                <span>🎯 تحديد مكان وحجم الشعار بالاستوديو المرئي</span>
                            </button>
                        </div>
                    </div>
                </div>

                <!-- TEXT OVERLAY & SHADOW & COLOR PICKER (Requirement 2 & 3) -->
                <div class="p-3 bg-slate-900/60 rounded-xl border border-slate-800 space-y-2">
                    <div class="flex items-center justify-between">
                        <label class="block text-xs font-semibold text-amber-300">✍️ كتابة نص وظل النص المخصص (Text Overlay & Shadow)</label>
                        <span id="text-preview-badge" class="hidden text-[10px] text-amber-400 bg-amber-500/10 px-2 py-0.5 rounded border border-amber-500/30">✓ مفعل</span>
                    </div>
                    <div class="space-y-2">
                        <input type="text" id="channel-overlay-text" oninput="updateTextLivePreview()" placeholder="مثال: BEIN SPORTS 1 HD أو بث مباشر" class="w-full bg-slate-950 border border-slate-700/80 rounded-xl px-3 py-1.5 text-xs text-white focus:outline-none focus:border-amber-500">
                        <div class="grid grid-cols-1 sm:grid-cols-3 gap-2">
                            <div>
                                <label class="block text-[10px] text-slate-400 mb-0.5">موضع النص</label>
                                <select id="channel-text-pos" onchange="updateTextLivePreview()" class="w-full bg-slate-950 border border-slate-700/80 rounded-lg px-2 py-1 text-xs text-white">
                                    <option value="top_right">أعلى اليمين (Top Right)</option>
                                    <option value="top_left">أعلى اليسار (Top Left)</option>
                                    <option value="bottom_right">أسفل اليمين (Bottom Right)</option>
                                    <option value="bottom_left">أسفل اليسار (Bottom Left)</option>
                                    <option value="center">في المنتصف (Center)</option>
                                    <option value="bottom_bar">شريط أسفل الشاشة (Bottom Bar)</option>
                                </select>
                            </div>
                            <div>
                                <label class="block text-[10px] text-slate-400 mb-0.5">لون الخط (لوحة الألوان الدائرية)</label>
                                <div class="flex items-center gap-1.5 mt-0.5">
                                    <input type="color" id="channel-text-color-picker" value="#ffffff" onchange="pickTextColor(this.value)" class="w-6 h-6 rounded-full cursor-pointer bg-transparent border-0 p-0" title="اختر أي لون مخصص">
                                    <div class="flex items-center gap-1">
                                        <button type="button" onclick="pickTextColor('#ffffff')" class="w-4 h-4 rounded-full bg-white border border-slate-600" title="أبيض"></button>
                                        <button type="button" onclick="pickTextColor('#facc15')" class="w-4 h-4 rounded-full bg-yellow-400 border border-slate-600" title="أصفر"></button>
                                        <button type="button" onclick="pickTextColor('#ef4444')" class="w-4 h-4 rounded-full bg-red-500 border border-slate-600" title="أحمر"></button>
                                        <button type="button" onclick="pickTextColor('#22c55e')" class="w-4 h-4 rounded-full bg-green-500 border border-slate-600" title="أخضر"></button>
                                        <button type="button" onclick="pickTextColor('#06b6d4')" class="w-4 h-4 rounded-full bg-cyan-400 border border-slate-600" title="سماوي"></button>
                                        <button type="button" onclick="pickTextColor('#f59e0b')" class="w-4 h-4 rounded-full bg-amber-500 border border-slate-600" title="ذهبي"></button>
                                    </div>
                                    <input type="hidden" id="channel-text-color" value="white">
                                </div>
                            </div>
                            <div>
                                <label class="block text-[10px] text-slate-400 mb-0.5">حجم الخط</label>
                                <select id="channel-text-size" onchange="updateTextLivePreview()" class="w-full bg-slate-950 border border-slate-700/80 rounded-lg px-2 py-1 text-xs text-white">
                                    <option value="18">صغير (18px)</option>
                                    <option value="26" selected>متوسط (26px)</option>
                                    <option value="34">كبير (34px)</option>
                                    <option value="42">كبير جداً (42px)</option>
                                </select>
                            </div>
                        </div>

                        <!-- Shadow Options (Requirement 3) -->
                        <div class="pt-1 flex items-center justify-between text-xs border-t border-slate-800">
                            <label class="flex items-center gap-1.5 text-slate-300 cursor-pointer">
                                <input type="checkbox" id="channel-text-shadow" onchange="updateTextLivePreview()" class="rounded bg-slate-900 text-amber-500">
                                <span>إظهار ظل للنص (Text Shadow)</span>
                            </label>
                            <div class="flex items-center gap-1.5 text-[11px] text-slate-400">
                                <span>لون الظل:</span>
                                <input type="color" id="channel-shadow-color" value="#000000" onchange="updateTextLivePreview()" class="w-5 h-5 rounded-full cursor-pointer bg-transparent border-0 p-0">
                            </div>
                        </div>

                        <!-- Live Text Preview -->
                        <div class="p-2 bg-slate-950 rounded-lg border border-slate-800 text-center">
                            <span id="text-live-preview" class="text-sm font-bold text-white transition-all">معاينة النص المباشر</span>
                        </div>
                    </div>
                </div>

                <!-- SCROLLING NEWS TICKER MARQUEE (Requirement 9) -->
                <div class="p-3 bg-slate-900/60 rounded-xl border border-slate-800 space-y-2">
                    <div class="flex items-center justify-between">
                        <label class="flex items-center gap-2 text-xs font-semibold text-yellow-300 cursor-pointer">
                            <input type="checkbox" id="channel-ticker-enabled" class="rounded bg-slate-900 text-yellow-500">
                            <span>📢 شريط إخباري متحرك أسفل الشاشة (Scrolling Marquee Ticker)</span>
                        </label>
                    </div>
                    <div class="space-y-2">
                        <input type="text" id="channel-ticker-text" placeholder="اكتب هنا نص الشريط الإخباري الذي تريده أن يمر طوال البث..." class="w-full bg-slate-950 border border-slate-700/80 rounded-xl px-3 py-1.5 text-xs text-white focus:outline-none focus:border-yellow-500">
                        <div class="grid grid-cols-1 sm:grid-cols-3 gap-2 text-xs">
                            <div>
                                <label class="block text-[10px] text-slate-400 mb-0.5">اتجاه حركة الشريط</label>
                                <select id="channel-ticker-dir" class="w-full bg-slate-950 border border-slate-700/80 rounded-lg px-2 py-1 text-xs text-white">
                                    <option value="rtl" selected>من اليمين لليسار (عربي RTL)</option>
                                    <option value="ltr">من اليسار لليمين (LTR)</option>
                                </select>
                            </div>
                            <div>
                                <label class="block text-[10px] text-slate-400 mb-0.5">سرعة التحرك</label>
                                <select id="channel-ticker-speed" class="w-full bg-slate-950 border border-slate-700/80 rounded-lg px-2 py-1 text-xs text-white">
                                    <option value="60">بطيء وهادئ (60px/s)</option>
                                    <option value="100">بطيء قياسي (100px/s)</option>
                                    <option value="140" selected>متوسط مريح (140px/s)</option>
                                    <option value="200">سريع (200px/s)</option>
                                    <option value="280">سريع جداً (280px/s)</option>
                                </select>
                            </div>
                            <div>
                                <label class="block text-[10px] text-slate-400 mb-0.5">موضع الشريط</label>
                                <select id="channel-ticker-pos" class="w-full bg-slate-950 border border-slate-700/80 rounded-lg px-2 py-1 text-xs text-white">
                                    <option value="bottom" selected>أسفل الشاشة (Bottom)</option>
                                    <option value="top">أعلى الشاشة (Top)</option>
                                </select>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- RTMP Push -->
                <div class="p-3 bg-slate-900/60 rounded-xl border border-slate-800">
                    <label class="block text-xs font-semibold text-slate-300 mb-1">📡 إعادة البث إلى منصة RTMP خارجية (YouTube / Facebook / Twitch)</label>
                    <input type="text" id="channel-rtmp" placeholder="rtmp://a.rtmp.youtube.com/live2/STREAM_KEY أو rtmps://..." class="w-full bg-slate-950 border border-slate-700/80 rounded-xl px-3 py-1.5 text-xs text-white focus:outline-none focus:border-brand-500 font-mono">
                    <p class="text-[10px] text-slate-500 mt-1">اختياري: للبث المزدوج (بث إلى المشاهدين M3U وإلى يوتيوب أو فيسبوك في نفس الوقت)</p>
                </div>

                <!-- Optional Output AES-128 DRM & Player Lock -->
                <div class="p-3 bg-emerald-950/20 rounded-xl border border-emerald-500/30 space-y-2.5">
                    <div class="flex items-center justify-between flex-wrap gap-1.5">
                        <label class="flex items-center gap-2 text-xs font-bold text-emerald-300 cursor-pointer">
                            <input type="checkbox" id="channel-output-drm-enabled" class="rounded bg-slate-900 border-slate-700 text-emerald-500">
                            <span>🔒 تشفير وحماية البث الصادر بـ DRM (AES-128 - اختياري)</span>
                        </label>
                        <span class="text-[10px] px-2 py-0.5 rounded bg-emerald-500/20 text-emerald-300 font-mono">HLS AES-128</span>
                    </div>
                    <p class="text-[10px] text-slate-400">عند تعبئة رمز القفل أو الترويسات أدناه، لن يشتغل رابط القناة الخارجي إلا بتمرير إعدادات الحماية/DRM المحددة:</p>
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-2">
                        <div>
                            <label class="block text-[10px] font-semibold text-slate-300 mb-1">مفتاح تشفير AES-128 (32 حرف HEX - اختياري)</label>
                            <input type="text" id="channel-output-drm-key" placeholder="يولّد تلقائياً إذا تُرك فارغاً" class="w-full bg-slate-900 border border-slate-700 rounded-lg px-3 py-1.5 text-xs font-mono text-emerald-200 placeholder-slate-600 focus:outline-none focus:border-emerald-400">
                        </div>
                        <div>
                            <label class="block text-[10px] font-semibold text-slate-300 mb-1">رمز قفل التشغيل (?key= أو X-DRM-Key - اختياري)</label>
                            <input type="text" id="channel-output-drm-secret" placeholder="مثال: MySecret123 (فارغ = مفتوح)" class="w-full bg-slate-900 border border-slate-700 rounded-lg px-3 py-1.5 text-xs font-mono text-white placeholder-slate-600 focus:outline-none focus:border-emerald-400">
                        </div>
                        <div>
                            <label class="block text-[10px] font-semibold text-slate-300 mb-1">قفل User-Agent مسموح للرابط (اختياري)</label>
                            <input type="text" id="channel-output-req-ua" placeholder="مثال: VLC أو اسم تطبيقك (فارغ = الكل)" class="w-full bg-slate-900 border border-slate-700 rounded-lg px-3 py-1.5 text-xs font-mono text-white placeholder-slate-600 focus:outline-none focus:border-emerald-400">
                        </div>
                        <div>
                            <label class="block text-[10px] font-semibold text-slate-300 mb-1">قفل Referer / دومين مسموح للرابط (اختياري)</label>
                            <input type="text" id="channel-output-req-ref" placeholder="مثال: mysite.com (فارغ = الكل)" class="w-full bg-slate-900 border border-slate-700 rounded-lg px-3 py-1.5 text-xs font-mono text-white placeholder-slate-600 focus:outline-none focus:border-emerald-400">
                        </div>
                    </div>
                </div>

                <div class="flex items-center gap-2">
                    <input type="checkbox" id="channel-autorestart" checked class="rounded bg-slate-900 border-slate-700 text-brand-600 focus:ring-0">
                    <label for="channel-autorestart" class="text-xs text-slate-300 font-semibold" data-i18n="auto_restart_chk">إعادة التشغيل التلقائي عند انقطاع المصدر (Auto-Reconnect)</label>
                </div>

                <div class="flex items-center justify-end gap-2 pt-2 border-t border-slate-800">
                    <button type="button" onclick="closeModal('modal-channel')" class="px-4 py-2 rounded-xl bg-slate-800 text-slate-300 text-xs font-semibold hover:bg-slate-700" data-i18n="cancel">إلغاء</button>
                    <button type="submit" class="px-5 py-2 rounded-xl bg-brand-600 hover:bg-brand-500 text-white text-xs font-semibold shadow-lg shadow-brand-600/20" data-i18n="save">حفظ القناة</button>
                </div>
            </form>
        </div>
    </div>

    <!-- MODAL: XTREAM / M3U REBROADCASTER (نافذة إعادة بث الإكستريم) -->
    <div id="modal-xtream" class="fixed inset-0 z-50 bg-black/80 backdrop-blur-sm hidden items-center justify-center p-4">
        <div class="glass w-full max-w-4xl max-h-[92vh] flex flex-col rounded-2xl border border-amber-500/30 shadow-2xl overflow-hidden animate-fade-in">
            <!-- Header -->
            <div class="flex items-center justify-between px-6 py-4 border-b border-slate-800 bg-slate-900/90">
                <div class="flex items-center gap-3">
                    <span class="p-2 rounded-xl bg-amber-500/20 text-amber-400 border border-amber-500/30">
                        <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-8l-4-4m0 0L8 8m4-4v12"/></svg>
                    </span>
                    <div>
                        <h3 class="text-base font-bold text-white flex items-center gap-2">
                            <span>📡 إعادة بث باقات وقنوات إكستريم (Xtream / M3U Rebroadcaster)</span>
                        </h3>
                        <p class="text-xs text-slate-400">استيراد وإعادة بث قنوات Xtream Codes و M3U بنقرة واحدة مع التحكم الكامل بالجودة والبافر</p>
                    </div>
                </div>
                <button type="button" onclick="closeModal('modal-xtream')" class="text-slate-400 hover:text-white text-lg font-bold p-1">&times;</button>
            </div>

            <!-- Body (Scrollable) -->
            <div class="p-6 space-y-4 overflow-y-auto flex-1">
                <!-- URL / Credentials Input Box -->
                <div class="p-4 bg-slate-950/80 rounded-xl border border-slate-800 space-y-3">
                    <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2">
                        <label class="block text-xs font-semibold text-amber-300">🔗 رابط اشتراك إكستريم أو ملف M3U:</label>
                        <button type="button" onclick="loadXtreamExampleUrl()" class="text-[11px] text-amber-400 hover:text-amber-300 bg-amber-500/10 hover:bg-amber-500/20 px-2.5 py-1 rounded-lg border border-amber-500/30 transition flex items-center gap-1">
                            <span>📋 تجربة الرابط التوضيحي المباشر</span>
                        </button>
                    </div>
                    <div class="flex flex-col sm:flex-row gap-2">
                        <input type="text" id="xtream-url-input" oninput="parseXtreamInputUrl()" placeholder="http://server.com:port/get.php?username=...&password=...&type=m3u_plus" class="flex-1 bg-slate-900 border border-slate-700/80 rounded-xl px-4 py-2.5 text-xs text-white font-mono focus:outline-none focus:border-amber-500">
                        <button type="button" id="btn-fetch-xtream" onclick="fetchXtreamCategories()" class="px-5 py-2.5 rounded-xl bg-gradient-to-r from-amber-600 to-orange-600 hover:from-amber-500 hover:to-orange-500 text-white text-xs font-bold shadow-lg shadow-amber-600/20 flex items-center justify-center gap-2 transition">
                            <svg id="fetch-spinner" class="w-4 h-4 hidden animate-spin" fill="none" viewBox="0 0 24 24"><circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle><path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8v8H4z"></path></svg>
                            <span id="fetch-btn-text">🔍 جلب وفحص الباقات</span>
                        </button>
                    </div>

                    <!-- Host / User / Pass breakdown -->
                    <div class="grid grid-cols-1 sm:grid-cols-3 gap-2 pt-1 text-xs">
                        <div>
                            <label class="text-[10px] text-slate-400 block mb-0.5">السيرفر (Server Host)</label>
                            <input type="text" id="xtream-host" placeholder="http://pro.netmos.ovh:7355" class="w-full bg-slate-900 border border-slate-700 rounded-lg px-2.5 py-1 text-xs text-slate-300 font-mono">
                        </div>
                        <div>
                            <label class="text-[10px] text-slate-400 block mb-0.5">اسم المستخدم (Username)</label>
                            <input type="text" id="xtream-user" placeholder="اسم المستخدم" class="w-full bg-slate-900 border border-slate-700 rounded-lg px-2.5 py-1 text-xs text-slate-300 font-mono">
                        </div>
                        <div>
                            <label class="text-[10px] text-slate-400 block mb-0.5">كلمة المرور (Password)</label>
                            <input type="text" id="xtream-pass" placeholder="كلمة المرور" class="w-full bg-slate-900 border border-slate-700 rounded-lg px-2.5 py-1 text-xs text-slate-300 font-mono">
                        </div>
                    </div>
                </div>

                <!-- Channels & Categories Explorer (Shown when fetched) -->
                <div id="xtream-results-box" class="hidden space-y-4">
                    <!-- Controls Bar -->
                    <div class="p-3 bg-slate-900/90 rounded-xl border border-slate-800 flex flex-col md:flex-row items-stretch md:items-center justify-between gap-3">
                        <!-- Category Selector -->
                        <div class="flex-1 flex items-center gap-2">
                            <label class="text-xs font-semibold text-slate-300 whitespace-nowrap">📁 الباقة / التصنيف:</label>
                            <select id="xtream-category-select" onchange="onXtreamCategoryChanged()" class="w-full bg-slate-950 border border-slate-700 rounded-lg px-3 py-1.5 text-xs text-white focus:outline-none focus:border-amber-500">
                                <option value="">اختر الباقة لعرض قنواتها...</option>
                            </select>
                        </div>
                        <!-- Search input -->
                        <div class="w-full md:w-56">
                            <input type="text" id="xtream-channel-search" oninput="filterXtreamChannelsList()" placeholder="بحث سريع في القنوات..." class="w-full bg-slate-950 border border-slate-700 rounded-lg px-3 py-1.5 text-xs text-white focus:outline-none focus:border-amber-500">
                        </div>
                        <!-- Select All / Deselect All -->
                        <div class="flex items-center gap-2 whitespace-nowrap">
                            <button type="button" onclick="toggleSelectAllXtream(true)" class="px-2.5 py-1 bg-slate-800 hover:bg-slate-700 text-slate-300 rounded text-xs border border-slate-700">تحديد الكل</button>
                            <button type="button" onclick="toggleSelectAllXtream(false)" class="px-2.5 py-1 bg-slate-800 hover:bg-slate-700 text-slate-300 rounded text-xs border border-slate-700">إلغاء التحديد</button>
                            <span id="xtream-selected-counter" class="text-xs text-amber-400 font-bold bg-amber-500/10 px-2 py-0.5 rounded border border-amber-500/30">0 محددة</span>
                        </div>
                    </div>

                    <!-- Channel Cards / Grid -->
                    <div class="glass rounded-xl border border-slate-800 p-2 max-h-60 overflow-y-auto">
                        <div id="xtream-channels-grid" class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-2">
                            <!-- Populated dynamically -->
                        </div>
                        <div id="xtream-channels-empty" class="py-8 text-center text-xs text-slate-400 hidden">
                            لم يتم العثور على قنوات في هذه الباقة أو بمصطلح البحث
                        </div>
                    </div>

                    <!-- Rebroadcast Options (Global for selected channels) -->
                    <div class="p-3.5 bg-slate-900/80 rounded-xl border border-indigo-500/30 space-y-3">
                        <div class="flex items-center justify-between">
                            <label class="block text-xs font-bold text-indigo-300">⚙️ إعدادات إعادة البث المباشر (نقي 100% بدون أي حقوق أو نصوص مضافة):</label>
                            <span class="text-[10px] text-emerald-400 font-semibold bg-emerald-500/10 px-2 py-0.5 rounded border border-emerald-500/30">✓ Passthrough 0% CPU - بدون حقوق</span>
                        </div>
                        <div class="grid grid-cols-1 sm:grid-cols-3 gap-3 text-xs">
                            <div>
                                <label class="text-[10px] text-slate-400 block mb-1">وضع المعالجة والجودة</label>
                                <select id="xtream-transcode-mode" class="w-full bg-slate-950 border border-slate-700 rounded-lg px-2.5 py-1.5 text-xs text-white focus:outline-none focus:border-indigo-400">
                                    <option value="copy" selected>Passthrough (نسخ مباشر بنفس الجودة الأصلية 1:1 - 0% معالج)</option>
                                    <option value="original">Original Quality H.264 (الحفاظ على الدقة الأصلية للرابط 1080p/4K)</option>
                                    <option value="smart">Smart Universal 720p (تصغير إلى 720p H.264)</option>
                                    <option value="1080p">1080p (Full HD - 4500k)</option>
                                    <option value="720p">720p (عالي الدقة - 2500k)</option>
                                    <option value="480p">480p (دقة متوسطة SD - 1200k)</option>
                                    <option value="360p">360p (منخفض للإنترنت الضعيف)</option>
                                </select>
                            </div>
                            <div>
                                <label class="text-[10px] text-slate-400 block mb-1">حجم البافر (Buffer بالثواني)</label>
                                <input type="number" id="xtream-buffer-duration" value="30" min="5" max="300" class="w-full bg-slate-950 border border-slate-700 rounded-lg px-2.5 py-1.5 text-xs text-white text-center font-mono focus:outline-none focus:border-indigo-400">
                            </div>
                            <div>
                                <label class="text-[10px] text-slate-400 block mb-1">صيغة بث المصدر المستورد</label>
                                <select id="xtream-stream-ext" class="w-full bg-slate-950 border border-slate-700 rounded-lg px-2.5 py-1.5 text-xs text-white focus:outline-none focus:border-indigo-400">
                                    <option value="ts" selected>MPEG-TS (.ts) - الأكثر استقراراً للرياضة</option>
                                    <option value="m3u8">HLS (.m3u8)</option>
                                </select>
                            </div>
                        </div>

                        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-2 pt-2 border-t border-slate-800/80 text-xs">
                            <div>
                                <label class="text-[10px] text-slate-400 block mb-1">صيغة المصدر (Format)</label>
                                <select id="xtream-imp-format" class="w-full bg-slate-950 border border-slate-700 rounded-lg px-2.5 py-1.5 text-xs text-white">
                                    <option value="auto" selected>تلقائي (Auto - أي صيغة)</option>
                                    <option value="mpegts">MPEG-TS (.ts)</option>
                                    <option value="hls">HLS (.m3u8)</option>
                                    <option value="dash">MPEG-DASH (.mpd + DRM)</option>
                                    <option value="flv">FLV</option>
                                </select>
                            </div>
                            <div>
                                <label class="text-[10px] text-slate-400 block mb-1">User-Agent للمصدر (اختياري)</label>
                                <input type="text" id="xtream-imp-ua" placeholder="VLC/3.0.18 أو مخصص" class="w-full bg-slate-950 border border-slate-700 rounded-lg px-2.5 py-1.5 text-xs font-mono text-white">
                            </div>
                            <div>
                                <label class="text-[10px] text-slate-400 block mb-1">Referer للمصدر (اختياري)</label>
                                <input type="text" id="xtream-imp-referer" placeholder="https://..." class="w-full bg-slate-950 border border-slate-700 rounded-lg px-2.5 py-1.5 text-xs font-mono text-white">
                            </div>
                            <div>
                                <label class="text-[10px] text-slate-400 block mb-1">مفتاح DRM ClearKey (اختياري)</label>
                                <input type="text" id="xtream-imp-drm-clearkey" placeholder="KID:KEY" class="w-full bg-slate-950 border border-slate-700 rounded-lg px-2.5 py-1.5 text-xs font-mono text-amber-200">
                            </div>
                        </div>

                        <div class="flex flex-wrap items-center gap-4 pt-1 text-xs">
                            <label class="flex items-center gap-1.5 text-slate-300 cursor-pointer">
                                <input type="checkbox" id="xtream-start-immediately" checked class="rounded bg-slate-900 text-indigo-500">
                                <span>بدء تشغيل القنوات المستوردة فوراً وبسرعة فائقة (Start Immediately)</span>
                            </label>
                            <label class="flex items-center gap-1.5 text-slate-300 cursor-pointer">
                                <input type="checkbox" id="xtream-auto-restart" checked class="rounded bg-slate-900 text-indigo-500">
                                <span>إعادة التشغيل التلقائي عند انقطاع البث (Auto-Restart)</span>
                            </label>
                            <label class="flex items-center gap-1.5 text-emerald-300 cursor-pointer">
                                <input type="checkbox" id="xtream-imp-output-drm" class="rounded bg-slate-900 text-emerald-500">
                                <span>🔒 تشفير البث الصادر AES-128 DRM</span>
                            </label>
                            <input type="text" id="xtream-imp-output-secret" placeholder="رمز قفل التشغيل ?key= (اختياري)" class="bg-slate-950 border border-emerald-500/40 rounded-lg px-2.5 py-1 text-xs font-mono text-white w-56">
                        </div>
                    </div>
                </div>
            </div>

            <!-- Footer -->
            <div class="px-6 py-4 border-t border-slate-800 bg-slate-900/90 flex flex-col sm:flex-row items-center justify-between gap-3">
                <span class="text-xs text-slate-400">القنوات المستوردة ستظهر تلقائياً في قائمة القنوات وقائمة التشغيل M3U بروابط سيرفرك</span>
                <div class="flex items-center gap-2 w-full sm:w-auto">
                    <button type="button" onclick="closeModal('modal-xtream')" class="w-full sm:w-auto px-4 py-2 rounded-xl bg-slate-800 text-slate-300 text-xs font-semibold hover:bg-slate-700 transition">إلغاء</button>
                    <button type="button" id="btn-import-xtream" onclick="importSelectedXtreamChannels()" disabled class="w-full sm:w-auto px-5 py-2 rounded-xl bg-gradient-to-r from-emerald-600 to-teal-600 hover:from-emerald-500 hover:to-teal-500 disabled:opacity-50 disabled:cursor-not-allowed text-white text-xs font-bold shadow-lg shadow-emerald-600/20 flex items-center justify-center gap-2 transition">
                        <svg id="import-spinner" class="w-4 h-4 hidden animate-spin" fill="none" viewBox="0 0 24 24"><circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle><path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8v8H4z"></path></svg>
                        <span id="import-btn-text">🚀 بدء إعادة بث القنوات المحددة</span>
                    </button>
                </div>
            </div>
        </div>
    </div>
    <div id="modal-rtmp" class="fixed inset-0 z-50 bg-black/70 backdrop-blur-sm hidden items-center justify-center p-4">
        <div class="glass max-w-lg w-full rounded-2xl border border-slate-800 p-6 shadow-2xl space-y-4">
            <div class="flex items-center justify-between border-b border-slate-800 pb-3">
                <h3 class="text-base font-bold text-white flex items-center gap-2">
                    <span class="w-2.5 h-2.5 rounded-full bg-red-500"></span>
                    <span id="modal-rtmp-title">إضافة إعادة بث RTMP جديدة</span>
                </h3>
                <button onclick="closeModal('modal-rtmp')" class="text-slate-400 hover:text-white">&times;</button>
            </div>
            <form onsubmit="saveRtmpStream(event)" class="space-y-4">
                <input type="hidden" id="rtmp-channel-id">
                <div>
                    <label class="block text-xs font-semibold text-slate-400 mb-1">اسم البث (Stream Title)</label>
                    <input type="text" id="rtmp-name" required placeholder="مثال: بث مباراة اليوم على يوتيوب" class="w-full bg-slate-900 border border-slate-700/80 rounded-xl px-4 py-2 text-sm text-white focus:outline-none focus:border-red-500">
                </div>
                <div>
                    <label class="block text-xs font-semibold text-slate-400 mb-1">معرف البث (Slug)</label>
                    <input type="text" id="rtmp-slug" required placeholder="مثال: youtube_live_1" pattern="[a-zA-Z0-9_-]+" class="w-full bg-slate-900 border border-slate-700/80 rounded-xl px-4 py-2 text-sm text-white focus:outline-none focus:border-red-500 font-mono text-xs">
                </div>
                <div>
                    <label class="block text-xs font-semibold text-slate-400 mb-1">رابط المصدر (Source Stream URL)</label>
                    <input type="text" id="rtmp-source" required placeholder="http://... / .m3u8 / rtsp://... / rtmp://..." class="w-full bg-slate-900 border border-slate-700/80 rounded-xl px-4 py-2 text-sm text-white focus:outline-none focus:border-red-500 font-mono text-xs">
                    <p class="text-[10px] text-emerald-400 mt-1">🔒 رابط المصدر محمي ومخفي بالكامل</p>
                </div>
                <div class="p-3 bg-red-950/20 border border-red-500/30 rounded-xl space-y-1">
                    <label class="block text-xs font-bold text-red-400">📡 رابط خادم ومفتاح وجهة RTMP (Destination RTMP URL + Key)</label>
                    <input type="text" id="rtmp-target" required placeholder="rtmp://a.rtmp.youtube.com/live2/xxxx-xxxx أو rtmps://..." class="w-full bg-slate-950 border border-red-500/50 rounded-xl px-3 py-2 text-xs font-mono text-white focus:outline-none focus:border-red-400">
                    <p class="text-[10px] text-slate-400">الصق الرابط الكامل مع مفتاح البث الصادر من منصتك (YouTube, Facebook, Twitch, Kick, إلخ).</p>
                </div>
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                    <div>
                        <label class="block text-xs font-semibold text-slate-400 mb-1">وضع المعالجة</label>
                        <select id="rtmp-mode" class="w-full bg-slate-900 border border-slate-700/80 rounded-xl px-3 py-2 text-xs text-white focus:outline-none focus:border-red-500">
                            <option value="copy" selected>Passthrough (نسخ فوري بنفس الدقة الأصلية 0% معالج)</option>
                            <option value="original">Original Quality H.264 (الحفاظ على الدقة الأصلية)</option>
                            <option value="smart">Smart 720p (تصغير إلى 720p H.264)</option>
                            <option value="1080p">1080p Full HD (4500k)</option>
                            <option value="720p">720p HD (2500k)</option>
                            <option value="480p">480p SD (1200k)</option>
                        </select>
                    </div>
                    <div>
                        <label class="block text-xs font-semibold text-slate-400 mb-1">ترميز الصوت</label>
                        <select id="rtmp-audio-codec" class="w-full bg-slate-900 border border-slate-700/80 rounded-xl px-3 py-2 text-xs text-white focus:outline-none focus:border-red-500">
                            <option value="aac" selected>AAC (قياسي ليوتيوب وفيسبوك)</option>
                            <option value="mp3">MP3</option>
                            <option value="mp2">MP2</option>
                            <option value="copy">Direct Copy</option>
                        </select>
                    </div>
                </div>
                <div class="flex items-center gap-2">
                    <input type="checkbox" id="rtmp-autorestart" checked class="rounded bg-slate-900 border-slate-700 text-red-600 focus:ring-0">
                    <label for="rtmp-autorestart" class="text-xs text-slate-300 font-semibold">إعادة الاتصال التلقائي عند انقطاع المصدر (Auto-Reconnect)</label>
                </div>
                <div class="flex items-center justify-end gap-2 pt-2 border-t border-slate-800">
                    <button type="button" onclick="closeModal('modal-rtmp')" class="px-4 py-2 rounded-xl bg-slate-800 text-slate-300 text-xs font-semibold hover:bg-slate-700">إلغاء</button>
                    <button type="submit" class="px-5 py-2 rounded-xl bg-red-600 hover:bg-red-500 text-white text-xs font-semibold shadow-lg shadow-red-600/20">حفظ وتشغيل البث</button>
                </div>
            </form>
        </div>
    </div>

    <!-- Add/Edit Scheduler Event Modal -->
    <div id="modal-scheduler" class="fixed inset-0 z-50 bg-black/70 backdrop-blur-sm hidden items-center justify-center p-4">
        <div class="glass max-w-lg w-full rounded-2xl border border-slate-800 p-6 shadow-2xl space-y-4">
            <div class="flex items-center justify-between border-b border-slate-800 pb-3">
                <h3 class="text-base font-bold text-white flex items-center gap-2">
                    <span class="w-2.5 h-2.5 rounded-full bg-purple-500"></span>
                    <span id="modal-scheduler-title">إضافة حدث وبث مجدول جديد</span>
                </h3>
                <button onclick="closeModal('modal-scheduler')" class="text-slate-400 hover:text-white text-lg font-bold">&times;</button>
            </div>
            <form onsubmit="saveSchedulerEvent(event)" class="space-y-4">
                <input type="hidden" id="scheduler-event-id">
                <div>
                    <label class="block text-xs font-semibold text-slate-300 mb-1">القناة المستهدفة</label>
                    <select id="scheduler-channel-id" required class="w-full bg-slate-900 border border-slate-700/80 rounded-xl px-4 py-2 text-sm text-white focus:outline-none focus:border-purple-500">
                    </select>
                </div>
                <div>
                    <label class="block text-xs font-semibold text-slate-300 mb-1">اسم الفعالية / المباراة</label>
                    <input type="text" id="scheduler-title" required placeholder="مثال: مباراة ريال مدريد ضد برشلونة" class="w-full bg-slate-900 border border-slate-700/80 rounded-xl px-4 py-2 text-sm text-white focus:outline-none focus:border-purple-500">
                </div>
                <div>
                    <label class="block text-xs font-semibold text-slate-300 mb-1">رابط بث الحدث (Event Stream URL)</label>
                    <input type="text" id="scheduler-source" required placeholder="http://... / .m3u8 / rtmp://..." class="w-full bg-slate-900 border border-slate-700/80 rounded-xl px-4 py-2 text-sm text-white focus:outline-none focus:border-purple-500 font-mono text-xs">
                </div>
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                    <div>
                        <label class="block text-xs font-semibold text-slate-300 mb-1">وقت وتاريخ البداية</label>
                        <input type="datetime-local" id="scheduler-start" required class="w-full bg-slate-900 border border-slate-700/80 rounded-xl px-3 py-2 text-xs text-white focus:outline-none focus:border-purple-500">
                    </div>
                    <div>
                        <label class="block text-xs font-semibold text-slate-300 mb-1">وقت وتاريخ النهاية</label>
                        <input type="datetime-local" id="scheduler-end" required class="w-full bg-slate-900 border border-slate-700/80 rounded-xl px-3 py-2 text-xs text-white focus:outline-none focus:border-purple-500">
                    </div>
                </div>
                <div class="p-3 bg-purple-950/20 rounded-xl border border-purple-500/30 text-[11px] text-slate-300 space-y-1">
                    <p class="font-bold text-purple-300">💡 كيف تعمل الجدولة التلقائية:</p>
                    <p>عند حلول وقت البداية، يتحول بث القناة تلقائياً إلى رابط هذا الحدث. وعند انتهاء الوقت، يعود البث تلقائياً للمصدر الاحتياطي (Fallback) دون انقطاع رابط القناة عن المشاهدين.</p>
                </div>
                <div class="flex items-center justify-end gap-2 pt-2 border-t border-slate-800">
                    <button type="button" onclick="closeModal('modal-scheduler')" class="px-4 py-2 rounded-xl bg-slate-800 text-slate-300 text-xs font-semibold hover:bg-slate-700">إلغاء</button>
                    <button type="submit" class="px-5 py-2 rounded-xl bg-purple-600 hover:bg-purple-500 text-white text-xs font-semibold shadow-lg shadow-purple-600/20">حفظ الحدث المجدول</button>
                </div>
            </form>
        </div>
    </div>

    <!-- Interactive Visual Studio Modal (الاستوديو المرئي لتحديد الأماكن والتأثيرات على البث المباشر) -->
    <div id="modal-visual-studio" class="fixed inset-0 z-50 bg-black/90 backdrop-blur-md hidden items-center justify-center p-4">
        <div class="glass max-w-3xl w-full rounded-2xl border border-slate-700 p-5 shadow-2xl space-y-4">
            <div class="flex items-center justify-between border-b border-slate-800 pb-3">
                <div class="flex items-center gap-2">
                    <span class="w-3 h-3 rounded-full bg-rose-500 animate-pulse"></span>
                    <h3 class="text-base font-bold text-white">الاستوديو المرئي (التحديد المباشر على شاشة البث)</h3>
                </div>
                <button type="button" onclick="closeModal('modal-visual-studio')" class="text-slate-400 hover:text-white text-lg font-bold">&times;</button>
            </div>

            <!-- Controls bar -->
            <div class="flex flex-wrap items-center justify-between gap-3 bg-slate-900/80 p-3 rounded-xl border border-slate-800 text-xs">
                <div class="flex items-center gap-2">
                    <span class="text-slate-400 font-semibold">العنصر المراد تحديده:</span>
                    <select id="vs-target-type" onchange="handleVsTargetChange()" class="bg-slate-950 border border-slate-700 rounded-lg px-2.5 py-1 text-white font-bold text-xs">
                        <option value="delogo" selected>🧼 منطقة إزالة الشعار (Delogo Inpaint)</option>
                        <option value="blur">🌫️ منطقة التمويه الضبابي (Blur Box)</option>
                        <option value="logo">🏷️ موضع الشعار المخصص (Custom Logo)</option>
                    </select>
                </div>
                <div class="flex items-center gap-2 font-mono text-[11px] text-cyan-400">
                    <span>X: <b id="vs-val-x">0</b></span>
                    <span>Y: <b id="vs-val-y">0</b></span>
                    <span>W: <b id="vs-val-w">120</b></span>
                    <span>H: <b id="vs-val-h">60</b></span>
                </div>
            </div>

            <!-- Interactive Video Canvas Container -->
            <div id="vs-container" style="touch-action: none;" class="relative aspect-video bg-black rounded-xl overflow-hidden border border-slate-700 select-none cursor-crosshair">
                <video id="vs-video" autoplay muted playsinline class="w-full h-full object-contain pointer-events-none"></video>

                <!-- Interactive Selection Box -->
                <div id="vs-box" style="top: 10%; left: 10%; width: 25%; height: 20%; touch-action: none;" class="absolute border-2 border-dashed border-rose-400 bg-rose-500/20 shadow-lg cursor-move flex items-center justify-center">
                    <span id="vs-box-label" class="text-[10px] font-bold text-white bg-black/70 px-1.5 py-0.5 rounded pointer-events-none">🧼 إزالة شعار</span>
                    <div id="vs-handle-br" class="absolute w-4 h-4 bg-rose-500 bottom-0 right-0 cursor-se-resize rounded-tl shadow"></div>
                    <div id="vs-handle-tl" class="absolute w-4 h-4 bg-rose-500 top-0 left-0 cursor-nw-resize rounded-br shadow"></div>
                </div>
            </div>

            <!-- Gesture hints and Presets Bar -->
            <div class="text-[11px] text-cyan-300/80 bg-cyan-950/20 px-3 py-1.5 rounded-lg border border-cyan-500/20 flex items-center justify-between">
                <span>📱 <b>للهواتف والشاشات اللمسية:</b> اسحب بإصبع واحد للتحريك، واستخدم إصبعين للتكبير والتصغير (Pinch-to-zoom).</span>
            </div>

            <div class="flex flex-wrap items-center justify-between gap-2 text-xs">
                <div class="flex items-center gap-1.5">
                    <span class="text-[11px] text-slate-400">مواضع سريعة:</span>
                    <button type="button" onclick="setVsPreset('top_right')" class="px-2 py-1 rounded bg-slate-800 hover:bg-slate-700 text-slate-300 text-[11px]">أعلى اليمين</button>
                    <button type="button" onclick="setVsPreset('top_left')" class="px-2 py-1 rounded bg-slate-800 hover:bg-slate-700 text-slate-300 text-[11px]">أعلى اليسار</button>
                    <button type="button" onclick="setVsPreset('bottom_right')" class="px-2 py-1 rounded bg-slate-800 hover:bg-slate-700 text-slate-300 text-[11px]">أسفل اليمين</button>
                    <button type="button" onclick="setVsPreset('bottom_left')" class="px-2 py-1 rounded bg-slate-800 hover:bg-slate-700 text-slate-300 text-[11px]">أسفل اليسار</button>
                    <button type="button" onclick="setVsPreset('center')" class="px-2 py-1 rounded bg-slate-800 hover:bg-slate-700 text-slate-300 text-[11px]">المنتصف</button>
                </div>
                <div class="flex items-center gap-2">
                    <button type="button" onclick="closeModal('modal-visual-studio')" class="px-4 py-2 rounded-xl bg-slate-800 text-slate-300 font-semibold hover:bg-slate-700">إلغاء</button>
                    <button type="button" onclick="applyVsCoordinates()" class="px-5 py-2 rounded-xl bg-gradient-to-r from-emerald-600 to-teal-600 hover:from-emerald-500 hover:to-teal-500 text-white font-bold shadow-lg shadow-emerald-600/20">
                        ✓ تطبيق هذه الإحداثيات على القناة
                    </button>
                </div>
            </div>
        </div>
    </div>

    <!-- Video Preview Player Modal -->
    <div id="modal-player" class="fixed inset-0 z-50 bg-black/85 backdrop-blur-md hidden items-center justify-center p-4">
        <div class="glass max-w-2xl w-full rounded-2xl border border-slate-800 p-6 shadow-2xl space-y-4">
            <div class="flex items-center justify-between border-b border-slate-800 pb-3">
                <h3 class="text-base font-bold text-white flex items-center gap-2">
                    <span class="w-2.5 h-2.5 rounded-full bg-emerald-500 pulse-live"></span>
                    <span id="player-title">معاينة البث المباشر</span>
                    <span id="player-resolution-badge" class="hidden text-[11px] font-mono px-2 py-0.5 rounded bg-emerald-500/15 text-emerald-300 border border-emerald-500/30"></span>
                </h3>
                <button onclick="closePlayerModal()" class="text-slate-400 hover:text-white">&times;</button>
            </div>
            
            <div class="relative aspect-video bg-black rounded-xl overflow-hidden border border-slate-800 flex items-center justify-center">
                <video id="preview-video" controls autoplay muted playsinline class="w-full h-full object-contain"></video>
                <div id="player-error" class="hidden absolute inset-0 bg-black/90 flex flex-col items-center justify-center text-center p-4">
                    <svg class="w-10 h-10 text-amber-500 mb-2" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 9v2m0 4h.01m-6.938 4h13.856c1.54 0 2.502-1.667 1.732-3L13.732 4c-.77-1.333-2.694-1.333-3.464 0L3.34 16c-.77 1.333.192 3 1.732 3z"/></svg>
                    <p class="text-sm text-slate-300 font-semibold" data-i18n="stream_not_ready">جاري إنشاء ملفات HLS... يرجى الانتظار 3 إلى 5 ثوانٍ ثم المحاولة مجدداً.</p>
                </div>
            </div>

            <!-- Player Buffer Control & Monitor (Requirement 5 & 6) -->
            <div class="p-3 bg-slate-900/90 rounded-xl border border-slate-800 space-y-2">
                <div class="flex items-center justify-between text-xs">
                    <span class="text-slate-300 font-semibold flex items-center gap-1.5">
                        <span class="w-2 h-2 rounded-full bg-cyan-400 animate-pulse"></span>
                        <span>مخزن البافر المؤقت (Live Buffer):</span>
                        <span id="player-buffer-seconds" class="font-mono text-cyan-400 font-bold">0.0 ثانية</span>
                    </span>
                    <span id="player-buffer-status" class="text-[11px] font-mono text-emerald-400 bg-emerald-500/10 px-2 py-0.5 rounded border border-emerald-500/20">مستقر ✓</span>
                </div>
                
                <!-- Buffer Progress Bar -->
                <div class="w-full bg-slate-950 rounded-full h-2 overflow-hidden border border-slate-800">
                    <div id="player-buffer-bar" class="bg-gradient-to-r from-cyan-500 to-emerald-400 h-full transition-all duration-300" style="width: 0%"></div>
                </div>

                <!-- Buffer Presets Switcher -->
                <div class="flex flex-wrap items-center justify-between gap-2 pt-1">
                    <span class="text-[11px] text-slate-400">تعديل بافر المشغل فوراً:</span>
                    <div class="flex flex-wrap gap-1.5" id="player-buffer-buttons">
                        <button type="button" onclick="setPlayerBufferPreset(15)" id="btn-buf-15" class="px-2.5 py-1 rounded-lg text-[11px] font-semibold bg-slate-800 text-slate-300 hover:text-white border border-slate-700 hover:border-cyan-500 transition">15 ث (منخفض)</button>
                        <button type="button" onclick="setPlayerBufferPreset(30)" id="btn-buf-30" class="px-2.5 py-1 rounded-lg text-[11px] font-semibold bg-cyan-600 text-white border border-cyan-400 shadow-sm transition">30 ث (متوازن)</button>
                        <button type="button" onclick="setPlayerBufferPreset(60)" id="btn-buf-60" class="px-2.5 py-1 rounded-lg text-[11px] font-semibold bg-slate-800 text-slate-300 hover:text-white border border-slate-700 hover:border-cyan-500 transition">60 ث (مستقر ضد التقطيع)</button>
                        <button type="button" onclick="setPlayerBufferPreset(120)" id="btn-buf-120" class="px-2.5 py-1 rounded-lg text-[11px] font-semibold bg-slate-800 text-slate-300 hover:text-white border border-slate-700 hover:border-cyan-500 transition">120 ث (فائق للنت الضعيف)</button>
                    </div>
                </div>

                <!-- Manual Buffer Input for Live Player -->
                <div class="flex items-center justify-between pt-2 border-t border-slate-800/80 text-xs">
                    <span class="text-slate-300 font-semibold flex items-center gap-1.5">
                        <span>✍️ كتابة حجم البافر يدوياً:</span>
                    </span>
                    <div class="flex items-center gap-1.5">
                        <input type="number" id="player-manual-buffer-val" min="3" max="600" value="30" placeholder="30" class="w-20 bg-slate-950 border border-slate-700 rounded-lg px-2.5 py-1 text-xs text-white text-center font-mono focus:outline-none focus:border-cyan-400">
                        <span class="text-xs text-slate-400">ثانية</span>
                        <button type="button" onclick="applyManualPlayerBuffer()" class="px-3 py-1 bg-cyan-600 hover:bg-cyan-500 text-white text-xs font-bold rounded-lg shadow transition">تطبيق</button>
                    </div>
                </div>
            </div>

            <div class="space-y-2">
                <div>
                    <label class="block text-xs font-semibold text-slate-400 mb-1">رابط البث السحابي المباشر (Cloudflare HTTPS):</label>
                    <div class="flex gap-2">
                        <input type="text" id="player-stream-url" readonly class="w-full bg-slate-900 border border-slate-700/80 rounded-xl px-3 py-2 text-xs font-mono text-emerald-400 select-all">
                        <button onclick="copyToClipboard('player-stream-url')" class="px-4 py-2 bg-slate-800 hover:bg-slate-700 text-white text-xs font-semibold rounded-xl border border-slate-700 whitespace-nowrap" data-i18n="copy">نسخ</button>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- Channel Stream Logs Modal -->
    <div id="modal-logs" class="fixed inset-0 z-50 bg-black/80 backdrop-blur-sm hidden items-center justify-center p-4">
        <div class="glass max-w-3xl w-full rounded-2xl border border-slate-800 p-6 shadow-2xl space-y-4">
            <div class="flex items-center justify-between border-b border-slate-800 pb-3">
                <h3 class="text-base font-bold text-white flex items-center gap-2">
                    <svg class="w-5 h-5 text-amber-500" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z"/></svg>
                    <span id="logs-title">سجل أحداث القناة (FFmpeg Logs)</span>
                </h3>
                <button onclick="closeModal('modal-logs')" class="text-slate-400 hover:text-white">&times;</button>
            </div>
            <div class="bg-slate-950 p-4 rounded-xl border border-slate-800/80 font-mono text-xs text-slate-300 max-h-96 overflow-y-auto whitespace-pre-wrap" id="logs-content">
                جاري جلب السجلات...
            </div>
            <div class="flex justify-end">
                <button onclick="closeModal('modal-logs')" class="px-4 py-2 bg-slate-800 hover:bg-slate-700 text-white text-xs font-semibold rounded-xl" data-i18n="close">إغلاق</button>
            </div>
        </div>
    </div>

    <!-- M3U Playlists Modal (Dual Links: Domain & IP) -->
    <div id="modal-m3u" class="fixed inset-0 z-50 bg-black/80 backdrop-blur-sm hidden items-center justify-center p-4">
        <div class="glass max-w-xl w-full rounded-2xl border border-slate-800 p-6 shadow-2xl space-y-4">
            <div class="flex items-center justify-between border-b border-slate-800 pb-3">
                <h3 class="text-base font-bold text-white flex items-center gap-2">
                    <svg class="w-5 h-5 text-blue-500" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-4l-4 4m0 0l-4-4m4 4V4"/></svg>
                    <span data-i18n="m3u_title">روابط قوائم تشغيل M3U</span>
                </h3>
                <button onclick="closeModal('modal-m3u')" class="text-slate-400 hover:text-white">&times;</button>
            </div>
            <p class="text-xs text-slate-300" data-i18n="m3u_intro">استخدم هذه الروابط في تطبيقات ومشغلات IPTV (مثل TiviMate, Smart IPTV, VLC, IPTV Smarters):</p>
            
            <div class="space-y-3">
                <!-- Server M3U Link -->
                <div>
                    <label class="block text-xs font-semibold text-emerald-400 mb-1">🔗 رابط M3U المباشر للسيرفر (موصى به لجميع المشغلات):</label>
                    <div class="flex gap-2">
                        <input type="text" id="m3u-server-url" readonly value="" class="w-full bg-slate-900 border border-emerald-500/40 rounded-xl px-3 py-2 text-xs font-mono text-emerald-300 select-all">
                        <button onclick="copyToClipboard('m3u-server-url')" class="px-4 py-2 bg-emerald-600 hover:bg-emerald-500 text-white text-xs font-semibold rounded-xl" data-i18n="copy">نسخ</button>
                    </div>
                </div>

                <!-- EPG XMLTV Link -->
                <div>
                    <label class="block text-xs font-semibold text-purple-300 mb-1">📅 رابط دليل البرامج والمباريات (XMLTV EPG URL):</label>
                    <div class="flex gap-2">
                        <input type="text" id="m3u-epg-url" readonly value="" class="w-full bg-slate-900 border border-purple-500/40 rounded-xl px-3 py-2 text-xs font-mono text-purple-300 select-all">
                        <button onclick="copyToClipboard('m3u-epg-url')" class="px-4 py-2 bg-purple-600 hover:bg-purple-500 text-white text-xs font-semibold rounded-xl" data-i18n="copy">نسخ</button>
                    </div>
                </div>

                <div class="pt-2">
                    <a id="m3u-download-link" href="/playlist.m3u" download="playlist.m3u" class="w-full py-2.5 px-4 rounded-xl bg-blue-600 hover:bg-blue-500 text-white font-semibold text-xs transition flex items-center justify-center gap-2">
                        <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-4l-4 4m0 0l-4-4m4 4V4"/></svg>
                        <span data-i18n="download_m3u_file">تحميل ملف playlist.m3u مباشرة</span>
                    </a>
                </div>
            </div>
        </div>
    </div>

    <!-- Add/Edit User Modal -->
    <div id="modal-user" class="fixed inset-0 z-50 bg-black/70 backdrop-blur-sm hidden items-center justify-center p-4">
        <div class="glass max-w-md w-full rounded-2xl border border-slate-800 p-6 shadow-2xl space-y-4">
            <div class="flex items-center justify-between border-b border-slate-800 pb-3">
                <h3 id="modal-user-title" class="text-base font-bold text-white" data-i18n="add_user_title">إنشاء مستخدم جديد</h3>
                <button onclick="closeModal('modal-user')" class="text-slate-400 hover:text-white">&times;</button>
            </div>
            <form onsubmit="saveUser(event)" class="space-y-4">
                <input type="hidden" id="user-edit-id" value="">
                <div>
                    <label class="block text-xs font-semibold text-slate-400 mb-1" data-i18n="th_username">اسم المستخدم</label>
                    <input type="text" id="user-username" required placeholder="مثال: client1" class="w-full bg-slate-900 border border-slate-700/80 rounded-xl px-4 py-2 text-sm text-white focus:outline-none focus:border-brand-500">
                </div>
                <div>
                    <label class="block text-xs font-semibold text-slate-400 mb-1"><span data-i18n="new_password">كلمة المرور</span> <span id="user-password-hint" class="text-[10px] text-slate-500 hidden">(اتركها فارغة للإبقاء على الحالية)</span></label>
                    <input type="password" id="user-password" required minlength="4" class="w-full bg-slate-900 border border-slate-700/80 rounded-xl px-4 py-2 text-sm text-white focus:outline-none focus:border-brand-500">
                </div>
                <div>
                    <label class="block text-xs font-semibold text-slate-400 mb-1" data-i18n="th_role">الرتبة</label>
                    <select id="user-role" class="w-full bg-slate-900 border border-slate-700/80 rounded-xl px-4 py-2 text-sm text-white focus:outline-none focus:border-brand-500">
                        <option value="viewer" data-i18n="role_viewer">مشاهد (بث وقوائم M3U فقط)</option>
                        <option value="admin" data-i18n="role_admin">مدير (تحكم كامل باللوحة)</option>
                    </select>
                </div>
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                    <div>
                        <label class="block text-xs font-semibold text-slate-400 mb-1">تاريخ الانتهاء (اختياري)</label>
                        <input type="date" id="user-exp-date" class="w-full bg-slate-900 border border-slate-700/80 rounded-xl px-3 py-2 text-xs text-white focus:outline-none focus:border-brand-500">
                    </div>
                    <div>
                        <label class="block text-xs font-semibold text-slate-400 mb-1">الحد الأقصى للاتصالات</label>
                        <input type="number" id="user-max-conns" min="0" value="0" placeholder="0 = غير محدود" class="w-full bg-slate-900 border border-slate-700/80 rounded-xl px-3 py-2 text-xs text-white focus:outline-none focus:border-brand-500">
                    </div>
                </div>
                <div class="flex items-center justify-end gap-2 pt-2 border-t border-slate-800">
                    <button type="button" onclick="closeModal('modal-user')" class="px-4 py-2 rounded-xl bg-slate-800 text-slate-300 text-xs font-semibold hover:bg-slate-700" data-i18n="cancel">إلغاء</button>
                    <button type="submit" id="user-submit-btn" class="px-5 py-2 rounded-xl bg-blue-600 hover:bg-blue-500 text-white text-xs font-semibold shadow-lg shadow-blue-600/20" data-i18n="create_user_btn">إنشاء الحساب</button>
                </div>
            </form>
        </div>
    </div>

    <!-- Notification Toast -->
    <div id="toast" class="fixed bottom-5 left-5 z-50 transform translate-y-20 opacity-0 transition-all duration-300 bg-slate-900 border border-slate-700 text-white px-4 py-3 rounded-xl shadow-2xl flex items-center gap-3 text-xs font-semibold">
        <span id="toast-icon">ℹ️</span>
        <span id="toast-msg">رسالة إشعار</span>
    </div>

    <!-- JavaScript Logic -->
    <script>
        const i18n = {{
            ar: {{
                sub_title: "نظام إعادة البث التلفزيوني السحابي",
                m3u_button: "قوائم M3U",
                logout: "خروج",
                cpu_usage: "استهلاك المعالج",
                ram_usage: "الذاكرة العشوائية",
                active_streams: "القنوات النشطة",
                disk_usage: "مساحة التخزين",
                tab_channels: "إدارة القنوات والبث",
                tab_users: "المستخدمين والتصاريح",
                tab_service: "خدمة النظام Systemd",
                search_placeholder: "بحث عن قناة...",
                add_channel: "إضافة قناة جديدة",
                th_channel: "القناة والاسم",
                th_mode: "وضع الجودة",
                th_status: "الحالة",
                th_viewers: "المشاهدين الآن",
                live_viewers: "المشاهدون الآن",
                all_links_label: "عبر كل الروابط",
                viewer_unit: "مشاهد",
                th_pid: "المعرف PID",
                th_autorestart: "إعادة التشغيل",
                th_actions: "التحكم والعمليات",
                loading: "جاري تحميل القنوات...",
                users_title: "إدارة المستخدمين والمشاهدين",
                users_subtitle: "أنشئ حسابات مشاهدين بروابط خاصة لحماية البث من المشاركة غير المصرح بها",
                add_user: "إضافة مستخدم",
                th_username: "اسم المستخدم",
                th_role: "الرتبة",
                th_user_status: "الحالة",
                th_token: "رمز الوصول (Token)",
                systemd_title: "خدمة التشغيل التلقائي (Systemd)",
                systemd_desc: "تشغيل اللوحة تلقائياً كخدمة خلفية على Ubuntu VPS حتى بعد إغلاق SSH أو إعادة التشغيل",
                systemd_help: "اضغط الزر أدناه لإنشاء ملف الخدمة iptv-panel.service وتفعيله بنقرة واحدة.",
                install_service_btn: "تثبيت وتفعيل خدمة Systemd الآن",
                change_pwd_title: "تغيير كلمة مرور المدير",
                change_pwd_desc: "تأمين حساب الإدارة بكلمة مرور قوية",
                new_password: "كلمة المرور الجديدة",
                confirm_password: "تأكيد كلمة المرور",
                save_password_btn: "حفظ كلمة المرور",
                modal_add_title: "إضافة قناة جديدة",
                modal_edit_title: "تعديل بيانات القناة",
                channel_name: "اسم القناة",
                channel_slug: "معرف البث (Slug)",
                slug_hint: "أحرف إنجليزية وأرقام وشرطات فقط بدون مسافات",
                channel_source: "رابط المصدر (Source Stream URL)",
                source_protected_hint: "🔒 يتم حماية هذا الرابط بالكامل ولن يظهر للمشاهدين نهائياً",
                channel_mode: "وضع المعالجة والجودة",
                opt_copy: "Passthrough (نسخ مباشر 1:1 بنفس الجودة الأصلية - 0% معالج)",
                opt_multi: "Multi-Quality ABR (جودات متعددة متكيفة: 720p + 480p + 360p)",
                auto_restart_chk: "إعادة التشغيل التلقائي عند انقطاع المصدر (Auto-Reconnect)",
                cancel: "إلغاء",
                save: "حفظ القناة",
                public_hls_url: "رابط بث HLS المحمي (M3U8):",
                copy: "نسخ",
                close: "إغلاق",
                stream_not_ready: "جاري إنشاء ملفات HLS... يرجى الانتظار 3 إلى 5 ثوانٍ ثم المحاولة مجدداً.",
                m3u_title: "روابط قوائم تشغيل M3U",
                m3u_intro: "استخدم هذه الروابط في تطبيقات ومشغلات IPTV (مثل TiviMate, Smart IPTV, VLC, IPTV Smarters):",
                download_m3u_file: "تحميل ملف playlist.m3u مباشرة",
                add_user_title: "إنشاء مستخدم جديد",
                role_viewer: "مشاهد (بث وقوائم M3U فقط)",
                role_admin: "مدير (تحكم كامل باللوحة)",
                create_user_btn: "إنشاء الحساب",
                copied: "تم النسخ إلى الحافظة بنجاح!",
                start_confirm: "هل تريد تشغيل بث هذه القناة؟",
                stop_confirm: "هل تريد إيقاف بث هذه القناة؟",
                delete_confirm: "هل أنت متأكد من حذف هذه القناة؟",
                channel_saved: "تم حفظ بيانات القناة بنجاح",
                channel_deleted: "تم حذف القناة",
                user_saved: "تم إنشاء المستخدم بنجاح",
                user_deleted: "تم حذف المستخدم",
                password_changed: "تم تغيير كلمة المرور بنجاح"
            }},
            en: {{
                sub_title: "Cloud IPTV Rebroadcasting System",
                m3u_button: "M3U Playlists",
                logout: "Logout",
                cpu_usage: "CPU Usage",
                ram_usage: "RAM Memory",
                active_streams: "Live Channels",
                disk_usage: "Disk Storage",
                tab_channels: "Channels & Streams",
                tab_users: "Users & Tokens",
                tab_service: "Systemd Service",
                search_placeholder: "Search channel...",
                add_channel: "Add New Channel",
                th_channel: "Channel & Name",
                th_mode: "Transcode Mode",
                th_status: "Status",
                th_viewers: "Live Viewers",
                live_viewers: "Live Viewers",
                all_links_label: "Across All Links",
                viewer_unit: "viewers",
                th_pid: "PID",
                th_autorestart: "Auto-Restart",
                th_actions: "Actions",
                loading: "Loading channels...",
                users_title: "Users & Viewers Management",
                users_subtitle: "Generate viewer accounts with secure tokens to protect your upstream sources",
                add_user: "Add User",
                th_username: "Username",
                th_role: "Role",
                th_user_status: "Status",
                th_token: "Access Token",
                systemd_title: "Systemd Background Service",
                systemd_desc: "Run the panel 24/7 as an Ubuntu VPS system service that persists across reboots",
                systemd_help: "Click below to auto-generate and enable iptv-panel.service in one click.",
                install_service_btn: "Install & Enable Systemd Service",
                change_pwd_title: "Change Admin Password",
                change_pwd_desc: "Secure the admin account with a strong password",
                new_password: "New Password",
                confirm_password: "Confirm Password",
                save_password_btn: "Save Password",
                modal_add_title: "Add New Channel",
                modal_edit_title: "Edit Channel",
                channel_name: "Channel Name",
                channel_slug: "Stream Slug",
                slug_hint: "Only English letters, digits, and hyphens without spaces",
                channel_source: "Source Stream URL",
                source_protected_hint: "🔒 This upstream URL is strictly hidden and never exposed to viewers",
                channel_mode: "Transcoding Mode",
                opt_copy: "Passthrough (Direct Copy 1:1 Original Quality - 0% CPU)",
                opt_multi: "Multi-Quality ABR (Adaptive Bitrate: 720p + 480p + 360p)",
                auto_restart_chk: "Auto-reconnect stream on disconnect",
                cancel: "Cancel",
                save: "Save Channel",
                public_hls_url: "Protected Public HLS URL (M3U8):",
                copy: "Copy",
                close: "Close",
                stream_not_ready: "HLS segments are initializing... Please wait 3-5 seconds and try again.",
                m3u_title: "M3U Playlist Links",
                m3u_intro: "Use these URLs in IPTV players (TiviMate, Smart IPTV, VLC, IPTV Smarters):",
                download_m3u_file: "Download playlist.m3u File",
                add_user_title: "Add New User",
                role_viewer: "Viewer (Stream & M3U only)",
                role_admin: "Admin (Full Control)",
                create_user_btn: "Create Account",
                copied: "Copied to clipboard successfully!",
                start_confirm: "Start this channel stream?",
                stop_confirm: "Stop this channel stream?",
                delete_confirm: "Are you sure you want to delete this channel?",
                channel_saved: "Channel saved successfully",
                channel_deleted: "Channel deleted",
                user_saved: "User created successfully",
                user_deleted: "User deleted",
                password_changed: "Password updated successfully"
            }}
        }};

        let currentLang = localStorage.getItem('iptv_lang') || 'ar';
        let currentChannels = [];
        let hlsPlayerInstance = null;
        let customDomain = {json.dumps(CUSTOM_DOMAIN)};
        const vpsIp = "{VPS_PUBLIC_IP}";

        function escapeHtml(val) {{
            if (val === null || val === undefined) return '';
            return String(val)
                .replace(/&/g, '&amp;')
                .replace(/</g, '&lt;')
                .replace(/>/g, '&gt;')
                .replace(/"/g, '&quot;')
                .replace(/'/g, '&#39;');
        }}

        function getBaseUrl() {{
            if (customDomain && customDomain.trim()) {{
                let cd = customDomain.trim();
                while (cd.endsWith('/')) {{
                    cd = cd.slice(0, -1);
                }}
                if (!cd.startsWith('http://') && !cd.startsWith('https://')) {{
                    cd = 'https://' + cd;
                }}
                return cd;
            }}
            return window.location.origin;
        }}

        function copyMainM3u() {{
            navigator.clipboard.writeText(`${{getBaseUrl()}}/playlist.m3u`).then(() => {{
                showToast('تم نسخ رابط M3U المباشر للخادم!');
            }});
        }}

        function applyLanguage(lang) {{
            currentLang = lang;
            localStorage.setItem('iptv_lang', lang);
            const html = document.documentElement;
            const langFlag = document.getElementById('lang-flag');
            const langBtnText = document.getElementById('lang-btn-text');

            if (lang === 'ar') {{
                html.dir = 'rtl';
                html.lang = 'ar';
                document.body.classList.remove('ltr');
                document.body.classList.add('rtl');
                langFlag.textContent = '🌐';
                langBtnText.textContent = 'English';
            }} else {{
                html.dir = 'ltr';
                html.lang = 'en';
                document.body.classList.remove('rtl');
                document.body.classList.add('ltr');
                langFlag.textContent = '🇸🇦';
                langBtnText.textContent = 'العربية';
            }}

            document.querySelectorAll('[data-i18n]').forEach(el => {{
                const key = el.getAttribute('data-i18n');
                if (i18n[lang] && i18n[lang][key]) {{
                    el.textContent = i18n[lang][key];
                }}
            }});

            document.querySelectorAll('[data-i18n-placeholder]').forEach(el => {{
                const key = el.getAttribute('data-i18n-placeholder');
                if (i18n[lang] && i18n[lang][key]) {{
                    el.placeholder = i18n[lang][key];
                }}
            }});
        }}

        function toggleLanguage() {{
            applyLanguage(currentLang === 'ar' ? 'en' : 'ar');
        }}

        function showToast(msg, isError = false) {{
            const toast = document.getElementById('toast');
            const toastMsg = document.getElementById('toast-msg');
            const toastIcon = document.getElementById('toast-icon');
            toastMsg.textContent = msg;
            toastIcon.textContent = isError ? '⚠️' : '✅';
            toast.className = `fixed bottom-5 left-5 z-50 transform transition-all duration-300 px-4 py-3 rounded-xl shadow-2xl flex items-center gap-3 text-xs font-semibold ${{isError ? 'bg-red-900/90 border border-red-700 text-white' : 'bg-slate-900 border border-slate-700 text-white'}}`;
            toast.classList.remove('translate-y-20', 'opacity-0');
            setTimeout(() => {{
                toast.classList.add('translate-y-20', 'opacity-0');
            }}, 3000);
        }}

        function copyToClipboard(elementId) {{
            const el = document.getElementById(elementId);
            el.select();
            navigator.clipboard.writeText(el.value).then(() => {{
                showToast(i18n[currentLang].copied);
            }});
        }}

        function switchTab(tab) {{
            ['channels', 'rtmp', 'scheduler', 'users', 'service', 'xtream_proxy', 'monitor', 'logs', 'p2p'].forEach(t => {{
                const panel = document.getElementById(`panel-${{t}}`);
                const btn = document.getElementById(`tab-btn-${{t}}`);
                if (!panel || !btn) return;
                if (t === tab) {{
                    panel.classList.remove('hidden');
                    btn.classList.add('text-brand-500', 'border-brand-500');
                    btn.classList.remove('text-slate-400', 'border-transparent');
                }} else {{
                    panel.classList.add('hidden');
                    btn.classList.remove('text-brand-500', 'border-brand-500');
                    btn.classList.add('text-slate-400', 'border-transparent');
                }}
            }});
            if (tab === 'rtmp') renderRtmpChannels();
            if (tab === 'scheduler') loadSchedulerEvents();
            if (tab === 'users') loadUsers();
            if (tab === 'service') loadDomainSettings();
            if (tab === 'xtream_proxy') loadXtreamProxyConfig();
            if (tab === 'monitor') loadMonitorOverview();
            if (tab === 'logs') loadAuditLogs();
            if (tab === 'p2p') loadP2PDistribution();
        }}

        async function fetchSystemMetrics() {{
            try {{
                const res = await fetch('/api/metrics');
                if (res.status === 401) {{
                    window.location.href = '/login';
                    return;
                }}
                const data = await res.json();
                
                document.getElementById('stat-cpu').textContent = `${{data.cpu_percent}}%`;
                document.getElementById('bar-cpu').style.width = `${{Math.min(100, data.cpu_percent)}}%`;
                
                document.getElementById('stat-ram').textContent = `${{data.ram.percent}}%`;
                document.getElementById('stat-ram-text').textContent = `${{data.ram.used_gb}} / ${{data.ram.total_gb}} GB`;
                document.getElementById('bar-ram').style.width = `${{Math.min(100, data.ram.percent)}}%`;

                document.getElementById('stat-disk').textContent = `${{data.disk.percent}}%`;
                document.getElementById('stat-disk-text').textContent = `${{data.disk.used_gb}} / ${{data.disk.total_gb}} GB`;
                document.getElementById('bar-disk').style.width = `${{Math.min(100, data.disk.percent)}}%`;

                if (data.total_viewers !== undefined) {{
                    document.getElementById('stat-viewers').textContent = data.total_viewers;
                }}
            }} catch (e) {{
                console.error("Metrics error:", e);
            }}
        }}

        async function loadChannels() {{
            try {{
                const res = await fetch('/api/channels');
                if (res.status === 401) {{
                    window.location.href = '/login';
                    return;
                }}
                currentChannels = await res.json();
                filterChannels();
                renderRtmpChannels();

                const liveCount = currentChannels.filter(c => c.status === 'running').length;
                document.getElementById('stat-live').textContent = liveCount;
                document.getElementById('stat-total-channels').textContent = `${{i18n[currentLang].th_channel}}: ${{currentChannels.length}}`;
                const livePercent = currentChannels.length > 0 ? (liveCount / currentChannels.length) * 100 : 0;
                document.getElementById('bar-live').style.width = `${{livePercent}}%`;

                const totalViewers = currentChannels.reduce((sum, c) => sum + (c.viewers || 0), 0);
                document.getElementById('stat-viewers').textContent = totalViewers;
            }} catch (e) {{
                console.error("Load channels error:", e);
            }}
        }}

        function previewChannelById(id) {{
            const c = currentChannels.find(x => Number(x.id) === Number(id));
            if (c) previewChannel(c.slug, c.name);
        }}

        function showLogsById(id) {{
            const c = currentChannels.find(x => Number(x.id) === Number(id));
            if (c) showLogs(c.id, c.name);
        }}

        function renderChannels(channels) {{
            const tbody = document.getElementById('channels-tbody');
            if (!channels || channels.length === 0) {{
                tbody.innerHTML = `<tr><td colspan="7" class="px-6 py-8 text-center text-slate-500 text-xs">لا توجد قنوات مضافة حالياً. اضغط "إضافة قناة جديدة" للبدء.</td></tr>`;
                return;
            }}

            tbody.innerHTML = channels.map(c => {{
                const cid = Number(c.id);
                const isLive = c.status === 'running';
                const statusBadge = isLive 
                    ? `<span class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-full text-xs font-semibold bg-emerald-500/20 text-emerald-400 border border-emerald-500/30"><span class="w-2 h-2 rounded-full bg-emerald-500 pulse-live"></span> LIVE</span>`
                    : `<span class="inline-flex items-center gap-1 px-2.5 py-1 rounded-full text-xs font-semibold bg-slate-800 text-slate-400 border border-slate-700">OFFLINE</span>`;

                const modeLabel = escapeHtml(c.transcode_mode === 'copy' ? 'Passthrough' : String(c.transcode_mode || 'copy').toUpperCase());
                const catBadge = c.category ? `<span class="inline-flex items-center gap-1 px-1.5 py-0.5 rounded text-[10px] bg-slate-800 text-cyan-300 border border-slate-700 mt-1">📁 ${{escapeHtml(c.category)}}</span>` : '';
                const fbBadge = c.active_source === 'fallback' ? `<span class="inline-flex items-center gap-1 px-1.5 py-0.5 rounded text-[10px] bg-purple-500/20 text-purple-300 border border-purple-500/30 mt-1">🔄 مصدر احتياطي</span>` : '';
                const drmOutBadge = (c.output_drm_enabled || c.output_drm_secret || c.output_required_ua || c.output_required_referer) ? `<span class="inline-flex items-center gap-1 px-1.5 py-0.5 rounded text-[10px] bg-emerald-500/20 text-emerald-300 border border-emerald-500/30 mt-1">🔐 محمي DRM</span>` : '';
                const logoBadge = (c.logo_url && c.logo_mode !== 'none') ? `<span class="inline-flex items-center gap-1 px-1.5 py-0.5 rounded text-[10px] bg-purple-500/20 text-purple-300 border border-purple-500/30 mt-1">🖼️ ${{escapeHtml(c.logo_mode)}}</span>` : '';
                const textBadge = c.overlay_text ? `<span class="inline-flex items-center gap-1 px-1.5 py-0.5 rounded text-[10px] bg-amber-500/20 text-amber-300 border border-amber-500/30 mt-1 font-mono">✍️ ${{escapeHtml(c.overlay_text)}}</span>` : '';
                const rtmpBadge = c.rtmp_push_url ? `<span class="inline-flex items-center gap-1 px-1.5 py-0.5 rounded text-[10px] bg-red-500/20 text-red-300 border border-red-500/30 mt-1 font-mono">📡 RTMP Out</span>` : '';
                const errSnippet = c.last_error ? `<div class="text-[10px] text-red-400 font-mono mt-1 max-w-[260px] truncate" title="${{escapeHtml(c.last_error)}}">⚠️ ${{escapeHtml(c.last_error)}}</div>` : '';

                return `
                    <tr class="hover:bg-slate-900/40 transition">
                        <td class="px-6 py-4">
                            <div class="font-bold text-white">${{escapeHtml(c.name)}}</div>
                            <div class="text-[11px] font-mono text-slate-400">/${{escapeHtml(c.slug)}}</div>
                            <div class="flex items-center gap-1.5 flex-wrap">${{catBadge}} ${{fbBadge}} ${{drmOutBadge}} ${{logoBadge}} ${{textBadge}} ${{rtmpBadge}}</div>
                            ${{errSnippet}}
                        </td>
                        <td class="px-6 py-4">
                            <span class="px-2 py-0.5 rounded text-xs font-mono font-semibold bg-slate-800 text-blue-400 border border-slate-700/60">${{modeLabel}}</span>
                        </td>
                        <td class="px-6 py-4">${{statusBadge}}</td>
                        <td class="px-6 py-4">
                            <div class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-full text-xs font-bold ${{c.viewers > 0 ? 'bg-emerald-500/20 text-emerald-400 border border-emerald-500/30' : 'bg-slate-800 text-slate-400 border border-slate-700/60'}}">
                                <span class="w-2 h-2 rounded-full ${{c.viewers > 0 ? 'bg-emerald-400 pulse-live' : 'bg-slate-600'}}"></span>
                                <span class="text-sm font-black">${{Number(c.viewers) || 0}}</span>
                                <span class="text-[10px] font-normal text-slate-400">${{escapeHtml(i18n[currentLang].viewer_unit || 'مشاهد')}}</span>
                            </div>
                        </td>
                        <td class="px-6 py-4 font-mono text-xs text-slate-400">${{escapeHtml(c.pid || '-')}}</td>
                        <td class="px-6 py-4">
                            <span class="text-xs ${{c.auto_restart ? 'text-emerald-400' : 'text-slate-500'}} font-semibold">
                                ${{c.auto_restart ? '✓ Enabled' : '✕ Disabled'}}
                            </span>
                        </td>
                        <td class="px-6 py-4 text-center">
                            <div class="flex items-center justify-center gap-1.5">
                                ${{isLive 
                                    ? `<button onclick="stopChannel(${{cid}})" title="إيقاف" class="p-2 rounded-lg bg-amber-500/20 hover:bg-amber-500/30 text-amber-400 border border-amber-500/30 transition">
                                         <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 10a1 1 0 011-1h4a1 1 0 011 1v4a1 1 0 01-1 1h-4a1 1 0 01-1-1v-4z"/></svg>
                                       </button>`
                                    : `<button onclick="startChannel(${{cid}})" title="تشغيل" class="p-2 rounded-lg bg-emerald-500/20 hover:bg-emerald-500/30 text-emerald-400 border border-emerald-500/30 transition">
                                         <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M14.752 11.168l-3.197-2.132A1 1 0 0010 9.87v4.263a1 1 0 001.555.832l3.197-2.132a1 1 0 000-1.664z"/><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/></svg>
                                       </button>`
                                }}
                                <button onclick="restartChannel(${{cid}})" title="إعادة تشغيل" class="p-2 rounded-lg bg-blue-500/20 hover:bg-blue-500/30 text-blue-400 border border-blue-500/30 transition">
                                    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15"/></svg>
                                </button>
                                <button onclick="previewChannelById(${{cid}})" title="معاينة الفيديو" class="p-2 rounded-lg bg-purple-500/20 hover:bg-purple-500/30 text-purple-400 border border-purple-500/30 transition">
                                    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"/><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M2.458 12C3.732 7.943 7.523 5 12 5c4.478 0 8.268 2.943 9.542 7-1.274 4.057-5.064 7-9.542 7-4.477 0-8.268-2.943-9.542-7z"/></svg>
                                </button>
                                <button onclick="showLogsById(${{cid}})" title="سجل FFmpeg" class="p-2 rounded-lg bg-slate-800 hover:bg-slate-700 text-slate-300 border border-slate-700 transition">
                                    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z"/></svg>
                                </button>
                                <button onclick="editChannel(${{cid}})" title="تعديل" class="p-2 rounded-lg bg-slate-800 hover:bg-slate-700 text-slate-300 border border-slate-700 transition">
                                    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M11 5H6a2 2 0 00-2 2v11a2 2 0 002 2h11a2 2 0 002-2v-5m-1.414-9.414a2 2 0 112.828 2.828L11.828 15H9v-2.828l8.586-8.586z"/></svg>
                                </button>
                                <button onclick="deleteChannel(${{cid}})" title="حذف" class="p-2 rounded-lg bg-red-600/20 hover:bg-red-600/30 text-red-400 border border-red-500/30 transition">
                                    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16"/></svg>
                                </button>
                            </div>
                        </td>
                    </tr>
                `;
            }}).join('');
        }}

        function filterChannels() {{
            const el = document.getElementById('search-input');
            const query = (el ? el.value : '').toLowerCase();
            if (!query) {{
                renderChannels(currentChannels);
                return;
            }}
            const filtered = currentChannels.filter(c => (c.name || '').toLowerCase().includes(query) || (c.slug || '').toLowerCase().includes(query));
            renderChannels(filtered);
        }}

        function renderRtmpChannels() {{
            const tbody = document.getElementById('rtmp-tbody');
            if (!tbody) return;
            const rtmpStreams = currentChannels.filter(c => Boolean(c.rtmp_push_url && c.rtmp_push_url.trim()));
            if (!rtmpStreams || rtmpStreams.length === 0) {{
                tbody.innerHTML = `<tr><td colspan="7" class="px-6 py-8 text-center text-slate-500 text-xs">لا توجد بثوث RTMP مضافة حالياً. اضغط "إضافة إعادة بث RTMP جديدة" بالأعلى لإعادة توجيه أي بث ليوتيوب أو فيسبوك فوراً.</td></tr>`;
                return;
            }}

            tbody.innerHTML = rtmpStreams.map(c => {{
                const cid = Number(c.id);
                const isLive = c.status === 'running';
                const statusBadge = isLive 
                    ? `<span class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-full text-xs font-semibold bg-red-500/20 text-red-400 border border-red-500/30"><span class="w-2 h-2 rounded-full bg-red-500 pulse-live"></span> بث مباشر LIVE</span>`
                    : `<span class="inline-flex items-center gap-1 px-2.5 py-1 rounded-full text-xs font-semibold bg-slate-800 text-slate-400 border border-slate-700">متوقف OFFLINE</span>`;

                const modeLabel = escapeHtml(c.transcode_mode === 'copy' ? 'Passthrough (0% CPU)' : String(c.transcode_mode || 'copy').toUpperCase());
                const rawRtmp = String(c.rtmp_push_url || '');
                const cleanRtmp = rawRtmp.length > 35 ? rawRtmp.substring(0, 32) + '...' : rawRtmp;
                const errSnippet = c.last_error ? `<div class="text-[10px] text-red-400 font-mono mt-1 max-w-[260px] truncate" title="${{escapeHtml(c.last_error)}}">⚠️ ${{escapeHtml(c.last_error)}}</div>` : '';

                return `
                    <tr class="hover:bg-slate-900/40 transition">
                        <td class="px-6 py-4">
                            <div class="font-bold text-white flex items-center gap-1.5">
                                <span class="w-2 h-2 rounded-full bg-red-500"></span>
                                ${{escapeHtml(c.name)}}
                            </div>
                            <div class="text-[11px] font-mono text-slate-400">/${{escapeHtml(c.slug)}}</div>
                            ${{errSnippet}}
                        </td>
                        <td class="px-6 py-4">
                            <div class="text-xs font-mono text-slate-300 max-w-[200px] truncate" title="${{escapeHtml(c.source_url)}}">${{escapeHtml(c.source_url)}}</div>
                        </td>
                        <td class="px-6 py-4">
                            <div class="text-xs font-mono text-red-400 bg-red-950/30 px-2.5 py-1 rounded-lg border border-red-500/30 max-w-[240px] truncate" title="${{escapeHtml(rawRtmp)}}">
                                📡 ${{escapeHtml(cleanRtmp)}}
                            </div>
                        </td>
                        <td class="px-6 py-4">
                            <span class="px-2 py-0.5 rounded text-xs font-mono font-semibold bg-slate-800 text-blue-400 border border-slate-700/60">${{modeLabel}}</span>
                            <div class="text-[10px] text-slate-400 mt-1 font-mono">${{escapeHtml((c.audio_codec || 'aac').toUpperCase())}}</div>
                        </td>
                        <td class="px-6 py-4">${{statusBadge}}</td>
                        <td class="px-6 py-4 font-mono text-xs text-slate-400">${{escapeHtml(c.pid || '-')}}</td>
                        <td class="px-6 py-4 text-center">
                            <div class="flex items-center justify-center gap-1.5">
                                ${{isLive 
                                    ? `<button onclick="stopChannel(${{cid}})" title="إيقاف" class="p-2 rounded-lg bg-amber-500/20 hover:bg-amber-500/30 text-amber-400 border border-amber-500/30 transition">
                                         <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 10a1 1 0 011-1h4a1 1 0 011 1v4a1 1 0 01-1 1h-4a1 1 0 01-1-1v-4z"/></svg>
                                       </button>`
                                    : `<button onclick="startChannel(${{cid}})" title="تشغيل" class="p-2 rounded-lg bg-emerald-500/20 hover:bg-emerald-500/30 text-emerald-400 border border-emerald-500/30 transition">
                                         <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M14.752 11.168l-3.197-2.132A1 1 0 0010 9.87v4.263a1 1 0 001.555.832l3.197-2.132a1 1 0 000-1.664z"/><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/></svg>
                                       </button>`
                                }}
                                <button onclick="restartChannel(${{cid}})" title="إعادة تشغيل" class="p-2 rounded-lg bg-blue-500/20 hover:bg-blue-500/30 text-blue-400 border border-blue-500/30 transition">
                                    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15"/></svg>
                                </button>
                                <button onclick="previewChannelById(${{cid}})" title="معاينة الفيديو" class="p-2 rounded-lg bg-purple-500/20 hover:bg-purple-500/30 text-purple-400 border border-purple-500/30 transition">
                                    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"/><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M2.458 12C3.732 7.943 7.523 5 12 5c4.478 0 8.268 2.943 9.542 7-1.274 4.057-5.064 7-9.542 7-4.477 0-8.268-2.943-9.542-7z"/></svg>
                                </button>
                                <button onclick="showLogsById(${{cid}})" title="سجل FFmpeg" class="p-2 rounded-lg bg-slate-800 hover:bg-slate-700 text-slate-300 border border-slate-700 transition">
                                    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z"/></svg>
                                </button>
                                <button onclick="editRtmpStream(${{cid}})" title="تعديل" class="p-2 rounded-lg bg-slate-800 hover:bg-slate-700 text-slate-300 border border-slate-700 transition">
                                    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M11 5H6a2 2 0 00-2 2v11a2 2 0 002 2h11a2 2 0 002-2v-5m-1.414-9.414a2 2 0 112.828 2.828L11.828 15H9v-2.828l8.586-8.586z"/></svg>
                                </button>
                                <button onclick="deleteChannel(${{cid}})" title="حذف" class="p-2 rounded-lg bg-red-600/20 hover:bg-red-600/30 text-red-400 border border-red-500/30 transition">
                                    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16"/></svg>
                                </button>
                            </div>
                        </td>
                    </tr>
                `;
            }}).join('');
        }}

        function openAddRtmpModal() {{
            document.getElementById('modal-rtmp-title').textContent = "إضافة إعادة بث RTMP جديدة";
            document.getElementById('rtmp-channel-id').value = '';
            document.getElementById('rtmp-name').value = '';
            document.getElementById('rtmp-slug').value = 'rtmp_' + Math.floor(1000 + Math.random() * 9000);
            document.getElementById('rtmp-source').value = '';
            document.getElementById('rtmp-target').value = '';
            document.getElementById('rtmp-mode').value = 'copy';
            document.getElementById('rtmp-audio-codec').value = 'aac';
            document.getElementById('rtmp-autorestart').checked = true;
            document.getElementById('modal-rtmp').classList.remove('hidden');
            document.getElementById('modal-rtmp').classList.add('flex');
        }}

        function editRtmpStream(id) {{
            const c = currentChannels.find(x => x.id === id);
            if (!c) return;
            document.getElementById('modal-rtmp-title').textContent = "تعديل بث RTMP: " + c.name;
            document.getElementById('rtmp-channel-id').value = c.id;
            document.getElementById('rtmp-name').value = c.name;
            document.getElementById('rtmp-slug').value = c.slug;
            document.getElementById('rtmp-source').value = c.source_url;
            document.getElementById('rtmp-target').value = c.rtmp_push_url || '';
            document.getElementById('rtmp-mode').value = c.transcode_mode || 'copy';
            document.getElementById('rtmp-audio-codec').value = c.audio_codec || 'aac';
            document.getElementById('rtmp-autorestart').checked = Boolean(c.auto_restart);
            document.getElementById('modal-rtmp').classList.remove('hidden');
            document.getElementById('modal-rtmp').classList.add('flex');
        }}

        async function saveRtmpStream(e) {{
            e.preventDefault();
            const id = document.getElementById('rtmp-channel-id').value;
            const targetUrl = document.getElementById('rtmp-target').value.trim();
            if (!targetUrl) {{
                showToast("يرجى إدخال رابط وجهة RTMP", true);
                return;
            }}

            const payload = {{
                name: document.getElementById('rtmp-name').value.trim(),
                slug: document.getElementById('rtmp-slug').value.trim(),
                source_url: document.getElementById('rtmp-source').value.trim(),
                rtmp_push_url: targetUrl,
                transcode_mode: document.getElementById('rtmp-mode').value,
                audio_codec: document.getElementById('rtmp-audio-codec').value,
                auto_restart: document.getElementById('rtmp-autorestart').checked ? 1 : 0
            }};

            const url = id ? `/api/channels/${{id}}` : '/api/channels';
            const method = id ? 'PUT' : 'POST';

            const res = await fetch(url, {{
                method: method,
                headers: {{ 'Content-Type': 'application/json' }},
                body: JSON.stringify(payload)
            }});

            if (res.ok) {{
                closeModal('modal-rtmp');
                showToast("✓ تم حفظ بث RTMP بنجاح!");
                loadChannels();
            }} else {{
                const err = await res.json();
                showToast(err.detail || "خطأ أثناء حفظ بث RTMP", true);
            }}
        }}

        async function startChannel(id) {{
            const res = await fetch(`/api/channels/${{id}}/start`, {{ method: 'POST' }});
            if (res.ok) {{
                showToast("تم إرسال أمر تشغيل القناة");
                loadChannels();
            }} else {{
                showToast("فشل تشغيل القناة", true);
            }}
        }}

        async function stopChannel(id) {{
            const res = await fetch(`/api/channels/${{id}}/stop`, {{ method: 'POST' }});
            if (res.ok) {{
                showToast("تم إيقاف القناة");
                loadChannels();
            }} else {{
                showToast("فشل إيقاف القناة", true);
            }}
        }}

        async function restartChannel(id) {{
            const res = await fetch(`/api/channels/${{id}}/restart`, {{ method: 'POST' }});
            if (res.ok) {{
                showToast("جاري إعادة تشغيل البث...");
                loadChannels();
            }} else {{
                showToast("فشل إعادة التشغيل", true);
            }}
        }}

        async function deleteChannel(id) {{
            if (!confirm(i18n[currentLang].delete_confirm)) return;
            const res = await fetch(`/api/channels/${{id}}`, {{ method: 'DELETE' }});
            if (res.ok) {{
                showToast(i18n[currentLang].channel_deleted);
                loadChannels();
            }} else {{
                showToast("خطأ في حذف القناة", true);
            }}
        }}

        function handleLogoInput(val) {{
            val = (val || '').trim();
            const modeSelect = document.getElementById('channel-logo-mode');
            const previewBox = document.getElementById('logo-preview-box');
            const previewImg = document.getElementById('logo-preview-img');
            const badge = document.getElementById('logo-preview-badge');

            if (val && (val.startsWith('http://') || val.startsWith('https://') || val.startsWith('/') || val.includes('.'))) {{
                if (previewImg) previewImg.src = val;
                if (previewBox) {{
                    previewBox.classList.remove('hidden');
                    previewBox.classList.add('flex');
                }}
                if (badge) badge.classList.remove('hidden');
                if (modeSelect && modeSelect.value === 'none') {{
                    modeSelect.value = 'fullscreen';
                }}
            }} else {{
                if (previewBox) {{
                    previewBox.classList.add('hidden');
                    previewBox.classList.remove('flex');
                }}
                if (badge) badge.classList.add('hidden');
            }}
        }}

        function handleTextInput(val) {{
            val = (val || '').trim();
            const badge = document.getElementById('text-preview-badge');
            if (badge) {{
                if (val) {{
                    badge.classList.remove('hidden');
                }} else {{
                    badge.classList.add('hidden');
                }}
            }}
        }}

        async function uploadLogoFile(input) {{
            if (!input.files || input.files.length === 0) return;
            const file = input.files[0];
            const formData = new FormData();
            formData.append('file', file);
            showToast("جاري رفع صورة الشعار من جهازك...");
            try {{
                const res = await fetch('/api/upload_logo', {{
                    method: 'POST',
                    body: formData
                }});
                const data = await res.json();
                if (res.ok && data.path) {{
                    document.getElementById('channel-logo').value = data.path;
                    handleLogoInput(data.path);
                    showToast("✓ تم رفع وحفظ الشعار على السيرفر بنجاح!");
                }} else {{
                    showToast(data.detail || "فشل رفع الملف", true);
                }}
            }} catch(e) {{
                showToast("خطأ أثناء رفع الملف", true);
            }}
        }}

        async function downloadAndTestLogo() {{
            const val = document.getElementById('channel-logo').value.trim();
            if (!val) {{
                showToast("يرجى كتابة أو لصق رابط الشعار أولاً", true);
                return;
            }}
            showToast("جاري فحص وتحميل الشعار محلياً...");
            try {{
                const res = await fetch('/api/test_logo', {{
                    method: 'POST',
                    headers: {{ 'Content-Type': 'application/json' }},
                    body: JSON.stringify({{ url: val }})
                }});
                const data = await res.json();
                if (res.ok && data.path) {{
                    document.getElementById('channel-logo').value = data.path;
                    handleLogoInput(data.path);
                    showToast("✓ تم فحص وتحميل الشعار وتخزينه بنجاح!");
                }} else {{
                    showToast(data.detail || "تعذر تحميل الشعار من هذا الرابط", true);
                }}
            }} catch(e) {{
                showToast("خطأ أثناء فحص الشعار", true);
            }}
        }}

        function setDimensionsInput(w, h, ar = 'pad') {{
            const wEl = document.getElementById('channel-custom-width');
            const hEl = document.getElementById('channel-custom-height');
            const arEl = document.getElementById('channel-aspect-ratio');
            if (wEl) wEl.value = (w !== undefined && w !== null) ? w : '';
            if (hEl) hEl.value = (h !== undefined && h !== null) ? h : '';
            if (arEl && ar) arEl.value = ar;
            updateDimBadge();
        }}

        function updateDimBadge() {{
            const w = document.getElementById('channel-custom-width')?.value;
            const h = document.getElementById('channel-custom-height')?.value;
            const badge = document.getElementById('channel-dim-badge');
            if (!badge) return;
            if (w && h) {{
                badge.innerText = `مخصص: ${{w}}x${{h}} px`;
                badge.className = "text-[10px] text-amber-300 font-mono bg-amber-500/10 px-2 py-0.5 rounded border border-amber-500/30";
            }} else {{
                badge.innerText = "تلقائي من وضع المعالجة";
                badge.className = "text-[10px] text-indigo-400 font-mono bg-indigo-500/10 px-2 py-0.5 rounded border border-indigo-500/30";
            }}
        }}

        function handleTranscodeModeChange(mode) {{
            const box = document.getElementById('multi-profiles-box');
            if (box) {{
                if (mode === 'multi') {{
                    box.classList.remove('hidden');
                }} else {{
                    box.classList.add('hidden');
                }}
            }}
            updateDimBadge();
        }}

        function pickTextColor(color) {{
            const input = document.getElementById('channel-text-color');
            if (input) input.value = color;
            const picker = document.getElementById('channel-text-color-picker');
            if (picker && color.startsWith('#')) {{
                picker.value = color;
            }}
            updateTextLivePreview();
        }}

        function updateTextLivePreview() {{
            const textEl = document.getElementById('channel-overlay-text');
            if (!textEl) return;
            const text = textEl.value.trim();
            const color = document.getElementById('channel-text-color').value || '#ffffff';
            const hasShadow = document.getElementById('channel-text-shadow').checked;
            const shadowColor = document.getElementById('channel-shadow-color').value || '#000000';
            const previewEl = document.getElementById('text-live-preview');
            const badge = document.getElementById('text-preview-badge');

            if (badge) {{
                if (text) badge.classList.remove('hidden');
                else badge.classList.add('hidden');
            }}

            if (previewEl) {{
                previewEl.textContent = text || 'معاينة النص المباشر';
                previewEl.style.color = color;
                if (hasShadow) {{
                    previewEl.style.textShadow = `2px 2px 4px ${{shadowColor}}, -1px -1px 2px ${{shadowColor}}`;
                }} else {{
                    previewEl.style.textShadow = 'none';
                }}
            }}
        }}

        let vsActiveHls = null;
        let vsDragging = false;
        let vsResizing = null;
        let vsStartX = 0, vsStartY = 0;
        let vsBoxLeft = 10, vsBoxTop = 10, vsBoxW = 25, vsBoxH = 20;

        function getVsRefDimensions() {{
            const modeDims = {{
                '144p': [256, 144], '160p': [284, 160], '240p': [426, 240], '320p': [568, 320],
                '360p': [640, 360], '480p': [854, 480], '576p': [1024, 576], '616p': [1096, 616],
                '720p': [1280, 720], 'smart': [1280, 720], '868p': [1544, 868], '900p': [1600, 900],
                '1080p': [1920, 1080], '1920p': [1920, 1080], '2160p': [3840, 2160]
            }};
            const mode = document.getElementById('channel-mode')?.value || '720p';
            let [refW, refH] = modeDims[mode] || [1280, 720];
            if (mode === 'copy' || mode === 'original') [refW, refH] = [1920, 1080];
            const cw = parseInt(document.getElementById('channel-custom-width')?.value || '');
            const ch = parseInt(document.getElementById('channel-custom-height')?.value || '');
            if (!isNaN(cw) && cw >= 128) refW = cw - (cw % 2);
            if (!isNaN(ch) && ch >= 96) refH = ch - (ch % 2);
            return {{ w: refW, h: refH }};
        }}

        function openVisualStudio() {{
            const slug = (document.getElementById('channel-slug').value || '').trim();
            const video = document.getElementById('vs-video');
            
            if (vsActiveHls) {{
                vsActiveHls.destroy();
                vsActiveHls = null;
            }}

            if (slug) {{
                const streamUrl = `${{window.location.origin}}/live/${{encodeURIComponent(slug)}}/index.m3u8`;
                if (Hls.isSupported()) {{
                    vsActiveHls = new Hls({{ enableWorker: true, lowLatencyMode: false }});
                    vsActiveHls.loadSource(streamUrl);
                    vsActiveHls.attachMedia(video);
                    vsActiveHls.on(Hls.Events.MANIFEST_PARSED, () => {{
                        video.play().catch(e => console.log('VS Play:', e));
                    }});
                }} else if (video.canPlayType('application/vnd.apple.mpegurl')) {{
                    video.src = streamUrl;
                    video.play().catch(e => console.log('VS Play:', e));
                }}
            }}

            handleVsTargetChange();
            initVsInteractiveBox();

            document.getElementById('modal-visual-studio').classList.remove('hidden');
            document.getElementById('modal-visual-studio').classList.add('flex');
        }}

        function openVisualStudioFor(target) {{
            const sel = document.getElementById('vs-target-type');
            if (sel && target) {{
                sel.value = target;
            }}
            openVisualStudio();
        }}

        function handleVsTargetChange() {{
            const target = document.getElementById('vs-target-type').value;
            const box = document.getElementById('vs-box');
            const label = document.getElementById('vs-box-label');
            const brHandle = document.getElementById('vs-handle-br');
            const tlHandle = document.getElementById('vs-handle-tl');
            const ref = getVsRefDimensions();
            
            if (target === 'delogo') {{
                label.textContent = "🧼 إزالة شعار (Delogo)";
                box.className = "absolute border-2 border-dashed border-rose-400 bg-rose-500/25 shadow-lg cursor-move flex items-center justify-center";
                if (brHandle) brHandle.className = "absolute w-4 h-4 bg-rose-500 bottom-0 right-0 cursor-se-resize rounded-tl shadow";
                if (tlHandle) tlHandle.className = "absolute w-4 h-4 bg-rose-500 top-0 left-0 cursor-nw-resize rounded-br shadow";
                const x = parseInt(document.getElementById('channel-delogo-x').value || '0');
                const y = parseInt(document.getElementById('channel-delogo-y').value || '0');
                const w = parseInt(document.getElementById('channel-delogo-w').value || '120');
                const h = parseInt(document.getElementById('channel-delogo-h').value || '60');
                updateVsBoxFromPixels(x, y, w, h);
            }} else if (target === 'logo') {{
                label.textContent = "🏷️ موضع الشعار (Logo)";
                box.className = "absolute border-2 border-dashed border-cyan-400 bg-cyan-500/25 shadow-lg cursor-move flex items-center justify-center";
                if (brHandle) brHandle.className = "absolute w-4 h-4 bg-cyan-500 bottom-0 right-0 cursor-se-resize rounded-tl shadow";
                if (tlHandle) tlHandle.className = "absolute w-4 h-4 bg-cyan-500 top-0 left-0 cursor-nw-resize rounded-br shadow";
                const defW = Math.round(ref.w * 0.16);
                const defH = Math.round(ref.h * 0.12);
                const x = parseInt(document.getElementById('channel-logo-x').value || (ref.w - defW - 40));
                const y = parseInt(document.getElementById('channel-logo-y').value || '40');
                const w = parseInt(document.getElementById('channel-logo-w')?.value || defW);
                const h = parseInt(document.getElementById('channel-logo-h')?.value || defH);
                updateVsBoxFromPixels(x, y, w, h);
            }} else {{
                label.textContent = "🌫️ تمويه ضبابي (Blur Box)";
                box.className = "absolute border-2 border-dashed border-indigo-400 bg-indigo-500/25 shadow-lg cursor-move flex items-center justify-center";
                if (brHandle) brHandle.className = "absolute w-4 h-4 bg-indigo-500 bottom-0 right-0 cursor-se-resize rounded-tl shadow";
                if (tlHandle) tlHandle.className = "absolute w-4 h-4 bg-indigo-500 top-0 left-0 cursor-nw-resize rounded-br shadow";
                const x = parseInt(document.getElementById('channel-blur-x').value || '0');
                const y = parseInt(document.getElementById('channel-blur-y').value || '0');
                const w = parseInt(document.getElementById('channel-blur-w').value || '120');
                const h = parseInt(document.getElementById('channel-blur-h').value || '60');
                updateVsBoxFromPixels(x, y, w, h);
            }}
        }}

        function updateVsBoxFromPixels(x, y, w, h) {{
            const ref = getVsRefDimensions();
            const leftPct = Math.max(0, Math.min(95, (x / ref.w) * 100));
            const topPct = Math.max(0, Math.min(95, (y / ref.h) * 100));
            const widthPct = Math.max(2, Math.min(100 - leftPct, (w / ref.w) * 100));
            const heightPct = Math.max(2, Math.min(100 - topPct, (h / ref.h) * 100));

            vsBoxLeft = leftPct;
            vsBoxTop = topPct;
            vsBoxW = widthPct;
            vsBoxH = heightPct;

            const box = document.getElementById('vs-box');
            if (box) {{
                box.style.left = `${{leftPct}}%`;
                box.style.top = `${{topPct}}%`;
                box.style.width = `${{widthPct}}%`;
                box.style.height = `${{heightPct}}%`;
            }}
            syncVsPixelDisplays();
        }}

        function syncVsPixelDisplays() {{
            const ref = getVsRefDimensions();
            const x = Math.round((vsBoxLeft / 100) * ref.w);
            const y = Math.round((vsBoxTop / 100) * ref.h);
            const w = Math.round((vsBoxW / 100) * ref.w);
            const h = Math.round((vsBoxH / 100) * ref.h);

            const vx = document.getElementById('vs-val-x');
            const vy = document.getElementById('vs-val-y');
            const vw = document.getElementById('vs-val-w');
            const vh = document.getElementById('vs-val-h');
            if (vx) vx.textContent = x;
            if (vy) vy.textContent = y;
            if (vw) vw.textContent = w;
            if (vh) vh.textContent = h;
        }}

        function setVsPreset(pos) {{
            const ref = getVsRefDimensions();
            const w = Math.round(ref.w * 0.15);
            const h = Math.round(ref.h * 0.10);
            let x = 0, y = 0;
            if (pos === 'top_right') {{
                x = ref.w - w - 30;
                y = 30;
            }} else if (pos === 'top_left') {{
                x = 30;
                y = 30;
            }} else if (pos === 'bottom_right') {{
                x = ref.w - w - 30;
                y = ref.h - h - 30;
            }} else if (pos === 'bottom_left') {{
                x = 30;
                y = ref.h - h - 30;
            }} else if (pos === 'center') {{
                x = Math.round((ref.w - w) / 2);
                y = Math.round((ref.h - h) / 2);
            }}
            updateVsBoxFromPixels(x, y, w, h);
        }}

        function initVsInteractiveBox() {{
            const container = document.getElementById('vs-container');
            const box = document.getElementById('vs-box');
            const brHandle = document.getElementById('vs-handle-br');
            const tlHandle = document.getElementById('vs-handle-tl');

            if (!box || box._inited) return;
            box._inited = true;

            box.addEventListener('mousedown', (e) => {{
                if (e.target === brHandle || e.target === tlHandle) return;
                vsDragging = true;
                vsStartX = e.clientX;
                vsStartY = e.clientY;
                e.preventDefault();
            }});

            if (brHandle) {{
                brHandle.addEventListener('mousedown', (e) => {{
                    vsResizing = 'br';
                    vsStartX = e.clientX;
                    vsStartY = e.clientY;
                    e.stopPropagation();
                    e.preventDefault();
                }});
            }}

            if (tlHandle) {{
                tlHandle.addEventListener('mousedown', (e) => {{
                    vsResizing = 'tl';
                    vsStartX = e.clientX;
                    vsStartY = e.clientY;
                    e.stopPropagation();
                    e.preventDefault();
                }});
            }}

            window.addEventListener('mousemove', (e) => {{
                if (!vsDragging && !vsResizing) return;
                const rect = container.getBoundingClientRect();
                const deltaXPct = ((e.clientX - vsStartX) / rect.width) * 100;
                const deltaYPct = ((e.clientY - vsStartY) / rect.height) * 100;

                if (vsDragging) {{
                    vsBoxLeft = Math.max(0, Math.min(100 - vsBoxW, vsBoxLeft + deltaXPct));
                    vsBoxTop = Math.max(0, Math.min(100 - vsBoxH, vsBoxTop + deltaYPct));
                    box.style.left = `${{vsBoxLeft}}%`;
                    box.style.top = `${{vsBoxTop}}%`;
                    vsStartX = e.clientX;
                    vsStartY = e.clientY;
                }} else if (vsResizing === 'br') {{
                    vsBoxW = Math.max(3, Math.min(100 - vsBoxLeft, vsBoxW + deltaXPct));
                    vsBoxH = Math.max(3, Math.min(100 - vsBoxTop, vsBoxH + deltaYPct));
                    box.style.width = `${{vsBoxW}}%`;
                    box.style.height = `${{vsBoxH}}%`;
                    vsStartX = e.clientX;
                    vsStartY = e.clientY;
                }} else if (vsResizing === 'tl') {{
                    const newW = vsBoxW - deltaXPct;
                    const newH = vsBoxH - deltaYPct;
                    if (newW > 3 && (vsBoxLeft + deltaXPct) >= 0) {{
                        vsBoxLeft += deltaXPct;
                        vsBoxW = newW;
                        box.style.left = `${{vsBoxLeft}}%`;
                        box.style.width = `${{vsBoxW}}%`;
                        vsStartX = e.clientX;
                    }}
                    if (newH > 3 && (vsBoxTop + deltaYPct) >= 0) {{
                        vsBoxTop += deltaYPct;
                        vsBoxH = newH;
                        box.style.top = `${{vsBoxTop}}%`;
                        box.style.height = `${{vsBoxH}}%`;
                        vsStartY = e.clientY;
                    }}
                }}
                syncVsPixelDisplays();
            }});

            window.addEventListener('mouseup', () => {{
                vsDragging = false;
                vsResizing = null;
            }});

            // Mobile & Touch Support: 1-finger drag and 2-finger pinch-to-scale
            let initialPinchDist = null;
            let initialPinchW = null;
            let initialPinchH = null;
            let initialCenterX = null;
            let initialCenterY = null;

            box.addEventListener('touchstart', (e) => {{
                if (e.touches.length === 1) {{
                    const t = e.touches[0];
                    if (e.target === brHandle || e.target === tlHandle) {{
                        vsResizing = (e.target === brHandle) ? 'br' : 'tl';
                    }} else {{
                        vsDragging = true;
                    }}
                    vsStartX = t.clientX;
                    vsStartY = t.clientY;
                }} else if (e.touches.length >= 2) {{
                    vsDragging = false;
                    vsResizing = null;
                    const t1 = e.touches[0];
                    const t2 = e.touches[1];
                    initialPinchDist = Math.hypot(t2.clientX - t1.clientX, t2.clientY - t1.clientY);
                    initialPinchW = vsBoxW;
                    initialPinchH = vsBoxH;
                    initialCenterX = vsBoxLeft + (vsBoxW / 2);
                    initialCenterY = vsBoxTop + (vsBoxH / 2);
                }}
                e.preventDefault();
            }}, {{ passive: false }});

            window.addEventListener('touchmove', (e) => {{
                const vsModal = document.getElementById('modal-visual-studio');
                if (!vsModal || !vsModal.classList.contains('flex')) return;

                if (e.touches.length >= 2 && initialPinchDist) {{
                    e.preventDefault();
                    const t1 = e.touches[0];
                    const t2 = e.touches[1];
                    const currDist = Math.hypot(t2.clientX - t1.clientX, t2.clientY - t1.clientY);
                    const scale = currDist / (initialPinchDist || 1);

                    const newW = Math.max(3, Math.min(95, initialPinchW * scale));
                    const newH = Math.max(3, Math.min(95, initialPinchH * scale));

                    vsBoxW = newW;
                    vsBoxH = newH;
                    vsBoxLeft = Math.max(0, Math.min(100 - vsBoxW, initialCenterX - (vsBoxW / 2)));
                    vsBoxTop = Math.max(0, Math.min(100 - vsBoxH, initialCenterY - (vsBoxH / 2)));

                    box.style.left = `${{vsBoxLeft}}%`;
                    box.style.top = `${{vsBoxTop}}%`;
                    box.style.width = `${{vsBoxW}}%`;
                    box.style.height = `${{vsBoxH}}%`;
                    syncVsPixelDisplays();
                }} else if (e.touches.length === 1 && (vsDragging || vsResizing)) {{
                    e.preventDefault();
                    const t = e.touches[0];
                    const rect = container.getBoundingClientRect();
                    const deltaXPct = ((t.clientX - vsStartX) / rect.width) * 100;
                    const deltaYPct = ((t.clientY - vsStartY) / rect.height) * 100;

                    if (vsDragging) {{
                        vsBoxLeft = Math.max(0, Math.min(100 - vsBoxW, vsBoxLeft + deltaXPct));
                        vsBoxTop = Math.max(0, Math.min(100 - vsBoxH, vsBoxTop + deltaYPct));
                        box.style.left = `${{vsBoxLeft}}%`;
                        box.style.top = `${{vsBoxTop}}%`;
                        vsStartX = t.clientX;
                        vsStartY = t.clientY;
                    }} else if (vsResizing === 'br') {{
                        vsBoxW = Math.max(3, Math.min(100 - vsBoxLeft, vsBoxW + deltaXPct));
                        vsBoxH = Math.max(3, Math.min(100 - vsBoxTop, vsBoxH + deltaYPct));
                        box.style.width = `${{vsBoxW}}%`;
                        box.style.height = `${{vsBoxH}}%`;
                        vsStartX = t.clientX;
                        vsStartY = t.clientY;
                    }} else if (vsResizing === 'tl') {{
                        const newW = vsBoxW - deltaXPct;
                        const newH = vsBoxH - deltaYPct;
                        if (newW > 3 && (vsBoxLeft + deltaXPct) >= 0) {{
                            vsBoxLeft += deltaXPct;
                            vsBoxW = newW;
                            box.style.left = `${{vsBoxLeft}}%`;
                            box.style.width = `${{vsBoxW}}%`;
                            vsStartX = t.clientX;
                        }}
                        if (newH > 3 && (vsBoxTop + deltaYPct) >= 0) {{
                            vsBoxTop += deltaYPct;
                            vsBoxH = newH;
                            box.style.top = `${{vsBoxTop}}%`;
                            box.style.height = `${{vsBoxH}}%`;
                            vsStartY = t.clientY;
                        }}
                    }}
                    syncVsPixelDisplays();
                }}
            }}, {{ passive: false }});

            window.addEventListener('touchend', (e) => {{
                if (e.touches.length === 0) {{
                    vsDragging = false;
                    vsResizing = null;
                    initialPinchDist = null;
                }} else if (e.touches.length === 1) {{
                    initialPinchDist = null;
                    vsStartX = e.touches[0].clientX;
                    vsStartY = e.touches[0].clientY;
                }}
            }});
        }}

        function applyVsCoordinates() {{
            const target = document.getElementById('vs-target-type').value;
            const ref = getVsRefDimensions();
            const x = Math.round((vsBoxLeft / 100) * ref.w);
            const y = Math.round((vsBoxTop / 100) * ref.h);
            const w = Math.max(10, Math.round((vsBoxW / 100) * ref.w));
            const h = Math.max(10, Math.round((vsBoxH / 100) * ref.h));

            if (target === 'delogo') {{
                const safeX = Math.max(2, Math.min(x, ref.w - w - 2));
                const safeY = Math.max(2, Math.min(y, ref.h - h - 2));
                document.getElementById('channel-enable-delogo').checked = true;
                document.getElementById('channel-delogo-x').value = safeX;
                document.getElementById('channel-delogo-y').value = safeY;
                document.getElementById('channel-delogo-w').value = w;
                document.getElementById('channel-delogo-h').value = h;
                showToast("✓ تم تطبيق إحداثيات Delogo الآمنة بنجاح!");
            }} else if (target === 'logo') {{
                document.getElementById('channel-logo-mode').value = 'custom';
                document.getElementById('channel-logo-x').value = x;
                document.getElementById('channel-logo-y').value = y;
                const lwEl = document.getElementById('channel-logo-w');
                const lhEl = document.getElementById('channel-logo-h');
                if (lwEl) lwEl.value = w;
                if (lhEl) lhEl.value = h;
                showToast("✓ تم تطبيق إحداثيات وحجم الشعار المخصص بنجاح!");
            }} else {{
                document.getElementById('channel-enable-blur').checked = true;
                document.getElementById('channel-blur-x').value = x;
                document.getElementById('channel-blur-y').value = y;
                document.getElementById('channel-blur-w').value = w;
                document.getElementById('channel-blur-h').value = h;
                showToast("✓ تم تطبيق إحداثيات التمويه Blur بنجاح!");
            }}
            closeModal('modal-visual-studio');
        }}

        function addCustomHeaderRow(key = '', val = '') {{
            const container = document.getElementById('custom-headers-container');
            if (!container) return;
            const row = document.createElement('div');
            row.className = 'custom-header-row flex items-center gap-2';
            
            const kInput = document.createElement('input');
            kInput.type = 'text';
            kInput.className = 'ch-key w-1/3 bg-slate-900 border border-slate-700 rounded-lg px-2.5 py-1 text-xs font-mono text-white placeholder-slate-600 focus:outline-none focus:border-blue-400';
            kInput.placeholder = 'Key (e.g. Authorization)';
            kInput.value = key || '';
            
            const vInput = document.createElement('input');
            vInput.type = 'text';
            vInput.className = 'ch-val flex-1 bg-slate-900 border border-slate-700 rounded-lg px-2.5 py-1 text-xs font-mono text-white placeholder-slate-600 focus:outline-none focus:border-blue-400';
            vInput.placeholder = 'Value (e.g. Bearer token...)';
            vInput.value = val || '';
            
            const delBtn = document.createElement('button');
            delBtn.type = 'button';
            delBtn.className = 'px-2.5 py-1 text-rose-400 hover:text-rose-300 bg-rose-500/10 hover:bg-rose-500/20 rounded-lg border border-rose-500/30 text-xs font-bold transition';
            delBtn.innerHTML = '&times;';
            delBtn.title = 'حذف هذا الـ Header';
            delBtn.onclick = function() {{ row.remove(); }};
            
            row.appendChild(kInput);
            row.appendChild(vInput);
            row.appendChild(delBtn);
            container.appendChild(row);
        }}

        function setBufferDurationInput(sec) {{
            const el = document.getElementById('channel-buffer-duration');
            if (el) el.value = sec;
            const h = document.getElementById('channel-buffer-hint');
            if (h) h.innerText = sec + ' ثانية';
        }}

        function applyManualPlayerBuffer() {{
            const input = document.getElementById('player-manual-buffer-val');
            let sec = parseInt(input ? input.value : 30);
            if (isNaN(sec) || sec < 3) sec = 3;
            if (sec > 600) sec = 600;
            if (input) input.value = sec;
            setPlayerBufferPreset(sec);
            showToast(`تم ضبط بافر المشغل يدوياً إلى ${{sec}} ثانية`);
        }}

        let xtreamCategories = [];
        let xtreamCurrentStreams = [];
        let xtreamSelectedMap = {{}};

        function openXtreamModal() {{
            const m = document.getElementById('modal-xtream');
            if (m) {{
                m.classList.remove('hidden');
                m.classList.add('flex');
            }}
            const urlInput = document.getElementById('xtream-url-input');
            if (urlInput && !urlInput.value.trim()) {{
                urlInput.value = 'http://pro.netmos.ovh:7355/get.php?username=31534790410213067&password=U09ZEDdu@6X!PeD&type=m3u_plus';
                parseXtreamInputUrl();
            }}
        }}

        function loadXtreamExampleUrl() {{
            const urlInput = document.getElementById('xtream-url-input');
            if (urlInput) {{
                urlInput.value = 'http://pro.netmos.ovh:7355/get.php?username=31534790410213067&password=U09ZEDdu@6X!PeD&type=m3u_plus';
                parseXtreamInputUrl();
                fetchXtreamCategories();
            }}
        }}

        function parseXtreamInputUrl() {{
            const u = (document.getElementById('xtream-url-input')?.value || '').trim();
            if (!u) return;
            try {{
                const urlObj = new URL(u);
                const host = `${{urlObj.protocol}}//${{urlObj.host}}`;
                const user = urlObj.searchParams.get('username') || '';
                const pass = urlObj.searchParams.get('password') || '';
                if (host) document.getElementById('xtream-host').value = host;
                if (user) document.getElementById('xtream-user').value = user;
                if (pass) document.getElementById('xtream-pass').value = pass;
            }} catch (e) {{}}
        }}

        async function fetchXtreamCategories() {{
            const url = (document.getElementById('xtream-url-input')?.value || '').trim();
            const host = (document.getElementById('xtream-host')?.value || '').trim();
            const user = (document.getElementById('xtream-user')?.value || '').trim();
            const pass = (document.getElementById('xtream-pass')?.value || '').trim();

            if (!url && (!host || !user || !pass)) {{
                showToast("يرجى إدخال رابط إكستريم أو بيانات السيرفر أولاً", true);
                return;
            }}

            const btn = document.getElementById('btn-fetch-xtream');
            const spinner = document.getElementById('fetch-spinner');
            const btnText = document.getElementById('fetch-btn-text');
            if (spinner) spinner.classList.remove('hidden');
            if (btnText) btnText.textContent = "جاري الفحص...";
            if (btn) btn.disabled = true;

            try {{
                const res = await fetch('/api/xtream/categories', {{
                    method: 'POST',
                    headers: {{ 'Content-Type': 'application/json' }},
                    body: JSON.stringify({{ url: url, host: host, username: user, password: pass }})
                }});
                const data = await res.json();
                if (!res.ok || !data.success) {{
                    showToast(data.detail || "تعذر الاتصال بسيرفر إكستريم", true);
                    return;
                }}

                xtreamCategories = data.categories || [];
                const catSelect = document.getElementById('xtream-category-select');
                if (catSelect) {{
                    catSelect.innerHTML = '<option value="">-- اختر الباقة لعرض قنواتها --</option>';
                    xtreamCategories.forEach(c => {{
                        const opt = document.createElement('option');
                        opt.value = c.id;
                        opt.textContent = (c.count !== null && c.count !== undefined) ? `${{c.name}} (${{c.count}} قناة)` : c.name;
                        catSelect.appendChild(opt);
                    }});
                }}

                document.getElementById('xtream-results-box')?.classList.remove('hidden');

                if (data.type === 'xtream' && xtreamCategories.length > 0) {{
                    if (catSelect) {{
                        catSelect.selectedIndex = 1;
                        onXtreamCategoryChanged();
                    }}
                    showToast(`✓ تم جلب ${{xtreamCategories.length}} باقة بنجاح!`);
                }} else if (data.type === 'm3u' && Array.isArray(data.channels)) {{
                    xtreamCurrentStreams = data.channels;
                    renderXtreamChannelsGrid(xtreamCurrentStreams);
                    showToast(`✓ تم جلب ${{xtreamCurrentStreams.length}} قناة من ملف M3U!`);
                }}
            }} catch (err) {{
                showToast("خطأ أثناء الاتصال بسيرفر إكستريم: " + err.message, true);
            }} finally {{
                if (spinner) spinner.classList.add('hidden');
                if (btnText) btnText.textContent = "🔍 جلب وفحص الباقات";
                if (btn) btn.disabled = false;
            }}
        }}

        async function onXtreamCategoryChanged() {{
            const catSelect = document.getElementById('xtream-category-select');
            const catId = catSelect ? catSelect.value : '';
            if (!catId) return;

            const host = (document.getElementById('xtream-host')?.value || '').trim();
            const user = (document.getElementById('xtream-user')?.value || '').trim();
            const pass = (document.getElementById('xtream-pass')?.value || '').trim();
            const ext = (document.getElementById('xtream-stream-ext')?.value || 'ts').trim();

            const grid = document.getElementById('xtream-channels-grid');
            if (grid) grid.innerHTML = '<div class="col-span-full py-8 text-center text-xs text-amber-400"><svg class="w-6 h-6 animate-spin mx-auto mb-2" fill="none" viewBox="0 0 24 24"><circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle><path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8v8H4z"></path></svg>جاري تحميل قنوات الباقة...</div>';

            try {{
                const res = await fetch('/api/xtream/streams', {{
                    method: 'POST',
                    headers: {{ 'Content-Type': 'application/json' }},
                    body: JSON.stringify({{ host: host, username: user, password: pass, category_id: catId, stream_ext: ext }})
                }});
                const data = await res.json();
                if (res.ok && data.channels) {{
                    xtreamCurrentStreams = data.channels;
                    renderXtreamChannelsGrid(xtreamCurrentStreams);
                }} else {{
                    showToast(data.detail || "تعذر جلب قنوات هذه الباقة", true);
                    if (grid) grid.innerHTML = '<div class="col-span-full py-4 text-center text-xs text-red-400">تعذر جلب القنوات</div>';
                }}
            }} catch (e) {{
                showToast("خطأ في جلب القنوات", true);
            }}
        }}

        function renderXtreamChannelsGrid(channels) {{
            const grid = document.getElementById('xtream-channels-grid');
            const empty = document.getElementById('xtream-channels-empty');
            if (!grid) return;
            grid.innerHTML = '';
            xtreamSelectedMap = {{}};

            if (!channels || channels.length === 0) {{
                if (empty) empty.classList.remove('hidden');
                updateXtreamCounter();
                return;
            }}
            if (empty) empty.classList.add('hidden');

            const frag = document.createDocumentFragment();
            channels.forEach((ch, idx) => {{
                xtreamSelectedMap[idx] = true;

                const card = document.createElement('div');
                card.className = 'flex items-center gap-2.5 p-2 rounded-xl bg-slate-950/70 border border-slate-800 hover:border-amber-500/40 transition cursor-pointer text-xs';
                card.id = `xtream-card-${{idx}}`;
                card.onclick = (e) => {{
                    if (e.target.tagName !== 'INPUT') {{
                        const cb = document.getElementById(`xtream-cb-${{idx}}`);
                        if (cb) {{
                            cb.checked = !cb.checked;
                            xtreamSelectedMap[idx] = cb.checked;
                            updateXtreamCounter();
                        }}
                    }}
                }};

                const cb = document.createElement('input');
                cb.type = 'checkbox';
                cb.id = `xtream-cb-${{idx}}`;
                cb.checked = true;
                cb.className = 'rounded bg-slate-900 text-amber-500 focus:ring-0 cursor-pointer';
                cb.onchange = (e) => {{
                    xtreamSelectedMap[idx] = e.target.checked;
                    updateXtreamCounter();
                }};

                const logoImg = document.createElement('img');
                logoImg.loading = 'lazy';
                logoImg.src = ch.logo || 'data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="%23f59e0b"><path d="M21 3H3c-1.1 0-2 .9-2 2v12c0 1.1.9 2 2 2h5v2h8v-2h5c1.1 0 1.99-.9 1.99-2L23 5c0-1.1-.9-2-2-2zm0 14H3V5h18v12z"/></svg>';
                logoImg.className = 'w-7 h-7 object-contain rounded bg-slate-900 border border-slate-800 p-0.5 flex-shrink-0';
                logoImg.onerror = () => {{ logoImg.src = 'data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="%2364748b"><path d="M21 3H3c-1.1 0-2 .9-2 2v12c0 1.1.9 2 2 2h5v2h8v-2h5c1.1 0 1.99-.9 1.99-2L23 5c0-1.1-.9-2-2-2zm0 14H3V5h18v12z"/></svg>'; }};

                const nameDiv = document.createElement('div');
                nameDiv.className = 'flex-1 min-w-0';
                const titleEl = document.createElement('div');
                titleEl.className = 'font-semibold text-slate-200 truncate';
                titleEl.textContent = ch.name || '';
                const urlEl = document.createElement('div');
                urlEl.className = 'text-[10px] text-slate-500 font-mono truncate';
                urlEl.textContent = ch.url || '';
                nameDiv.appendChild(titleEl);
                nameDiv.appendChild(urlEl);

                card.appendChild(cb);
                card.appendChild(logoImg);
                card.appendChild(nameDiv);
                frag.appendChild(card);
            }});
            grid.appendChild(frag);

            updateXtreamCounter();
        }}

        function filterXtreamChannelsList() {{
            const q = (document.getElementById('xtream-channel-search')?.value || '').toLowerCase();
            const grid = document.getElementById('xtream-channels-grid');
            if (!grid) return;
            const cards = grid.children;
            let visibleCount = 0;
            for (let i = 0; i < cards.length; i++) {{
                const card = cards[i];
                const text = card.textContent.toLowerCase();
                if (text.includes(q)) {{
                    card.style.display = '';
                    visibleCount++;
                }} else {{
                    card.style.display = 'none';
                }}
            }}
            const empty = document.getElementById('xtream-channels-empty');
            if (empty) {{
                if (visibleCount === 0) empty.classList.remove('hidden');
                else empty.classList.add('hidden');
            }}
        }}

        function toggleSelectAllXtream(selectAll) {{
            const grid = document.getElementById('xtream-channels-grid');
            if (!grid) return;
            const cards = grid.children;
            for (let i = 0; i < cards.length; i++) {{
                const card = cards[i];
                if (card.style.display !== 'none') {{
                    const cb = card.querySelector('input[type="checkbox"]');
                    if (cb) {{
                        cb.checked = selectAll;
                        const idx = parseInt(cb.id.replace('xtream-cb-', ''));
                        xtreamSelectedMap[idx] = selectAll;
                    }}
                }}
            }}
            updateXtreamCounter();
        }}

        function updateXtreamCounter() {{
            const count = Object.values(xtreamSelectedMap).filter(Boolean).length;
            const counter = document.getElementById('xtream-selected-counter');
            if (counter) counter.textContent = `${{count}} قناة محددة`;
            const importBtn = document.getElementById('btn-import-xtream');
            if (importBtn) {{
                importBtn.disabled = (count === 0);
            }}
            const btnText = document.getElementById('import-btn-text');
            if (btnText) {{
                btnText.textContent = count > 0 ? `🚀 بدء إعادة بث القنوات المحددة (${{count}} قنوات)` : "🚀 بدء إعادة بث القنوات المحددة";
            }}
        }}

        async function importSelectedXtreamChannels() {{
            const selectedChannels = [];
            Object.keys(xtreamSelectedMap).forEach(idx => {{
                if (xtreamSelectedMap[idx] && xtreamCurrentStreams[idx]) {{
                    selectedChannels.push(xtreamCurrentStreams[idx]);
                }}
            }});

            if (selectedChannels.length === 0) {{
                showToast("يرجى تحديد قناة واحدة على الأقل للاستيراد", true);
                return;
            }}

            const mode = document.getElementById('xtream-transcode-mode')?.value || 'copy';
            const buffer = parseInt(document.getElementById('xtream-buffer-duration')?.value || '30');
            const startImm = document.getElementById('xtream-start-immediately')?.checked ?? true;
            const autoRestart = document.getElementById('xtream-auto-restart')?.checked ? 1 : 0;
            const impFormat = document.getElementById('xtream-imp-format')?.value || 'auto';
            const impUa = (document.getElementById('xtream-imp-ua')?.value || '').trim();
            const impRef = (document.getElementById('xtream-imp-referer')?.value || '').trim();
            const impDrm = (document.getElementById('xtream-imp-drm-clearkey')?.value || '').trim();
            const impOutDrm = document.getElementById('xtream-imp-output-drm')?.checked ? 1 : 0;
            const impOutSecret = (document.getElementById('xtream-imp-output-secret')?.value || '').trim();

            const btn = document.getElementById('btn-import-xtream');
            const spinner = document.getElementById('import-spinner');
            const btnText = document.getElementById('import-btn-text');
            if (spinner) spinner.classList.remove('hidden');
            if (btnText) btnText.textContent = `جاري استيراد وبدء إعادة بث ${{selectedChannels.length}} قناة بدون حقوق...`;
            if (btn) btn.disabled = true;

            try {{
                const res = await fetch('/api/xtream/import', {{
                    method: 'POST',
                    headers: {{ 'Content-Type': 'application/json' }},
                    body: JSON.stringify({{
                        channels: selectedChannels,
                        transcode_mode: mode,
                        buffer_duration: buffer,
                        auto_restart: autoRestart,
                        start_immediately: startImm,
                        source_format: impFormat,
                        source_quality_policy: 'highest',
                        http_user_agent: impUa,
                        http_referer: impRef,
                        drm_clearkey: impDrm,
                        output_drm_enabled: impOutDrm,
                        output_drm_secret: impOutSecret
                    }})
                }});
                const data = await res.json();
                if (res.ok && data.success) {{
                    showToast(`✓ تم استيراد وبدء إعادة بث ${{data.imported_count}} قناة بنجاح وبسرعة فائقة (بدون أي حقوق أو نصوص)!`);
                    closeModal('modal-xtream');
                    await loadChannels();
                }} else {{
                    showToast(data.detail || "فشل استيراد القنوات", true);
                }}
            }} catch (err) {{
                showToast("خطأ أثناء الاستيراد: " + err.message, true);
            }} finally {{
                if (spinner) spinner.classList.add('hidden');
                updateXtreamCounter();
                if (btn) btn.disabled = false;
            }}
        }}

        function openAddChannelModal() {{
            try {{
                const modalTitle = document.getElementById('modal-channel-title-text') || document.getElementById('modal-channel-title');
                if (modalTitle) modalTitle.textContent = i18n[currentLang].modal_add_title;

                const setVal = (id, val) => {{
                    const el = document.getElementById(id);
                    if (el) el.value = val;
                }};
                const setChk = (id, chk) => {{
                    const el = document.getElementById(id);
                    if (el) el.checked = Boolean(chk);
                }};

                setVal('channel-id', '');
                setVal('channel-name', '');
                setVal('channel-slug', '');
                setVal('channel-category', 'عام');
                setVal('channel-epg-id', '');
                setVal('channel-sort-order', '0');
                setVal('channel-source', '');
                setVal('channel-source-format', 'auto');
                setVal('channel-source-quality-policy', 'highest');
                const probeBoxNew = document.getElementById('channel-probe-result');
                if (probeBoxNew) {{
                    probeBoxNew.classList.add('hidden');
                    probeBoxNew.textContent = '';
                }}
                setVal('channel-drm-clearkey', '');
                setVal('channel-fallback-source', '');
                setVal('channel-user-agent', '');
                setVal('channel-referer', '');
                setVal('channel-origin', '');
                setVal('channel-cookie', '');
                const chCont = document.getElementById('custom-headers-container');
                if (chCont) chCont.innerHTML = '';
                setVal('channel-mode', 'copy');
                handleTranscodeModeChange('copy');
                setVal('channel-custom-width', '');
                setVal('channel-custom-height', '');
                setVal('channel-aspect-ratio', 'pad');
                updateDimBadge();
                setVal('channel-buffer-duration', '30');
                const bHint = document.getElementById('channel-buffer-hint');
                if (bHint) bHint.innerText = '30 ثانية';
                setChk('channel-ultra-buffer', false);
                setChk('channel-p2p-enabled', true);
                setVal('channel-p2p-timeout', '');
                setVal('channel-p2p-max-peers', '');
                setVal('channel-p2p-rollout', '');
                setVal('channel-audio-codec', 'aac');
                setVal('channel-voice-effect', 'none');
                setVal('channel-color-enhancement', 'none');

                // Delogo & blur
                setChk('channel-enable-delogo', false);
                setVal('channel-delogo-x', '2');
                setVal('channel-delogo-y', '2');
                setVal('channel-delogo-w', '140');
                setVal('channel-delogo-h', '60');

                setChk('channel-enable-blur', false);
                setVal('channel-blur-x', '0');
                setVal('channel-blur-y', '0');
                setVal('channel-blur-w', '120');
                setVal('channel-blur-h', '60');
                setVal('channel-blur-power', '10');

                // Logo
                setVal('channel-logo', '');
                setVal('channel-logo-mode', 'none');
                setVal('channel-logo-x', '');
                setVal('channel-logo-y', '');
                setVal('channel-logo-w', '');
                setVal('channel-logo-h', '');

                // Text overlay
                setVal('channel-overlay-text', '');
                setVal('channel-text-pos', 'top_right');
                setVal('channel-text-color', 'white');
                setVal('channel-text-size', '26');
                setChk('channel-text-shadow', false);
                setVal('channel-shadow-color', '#000000');

                // Ticker marquee
                setChk('channel-ticker-enabled', false);
                setVal('channel-ticker-text', '');
                setVal('channel-ticker-dir', 'rtl');
                setVal('channel-ticker-speed', '140');
                setVal('channel-ticker-pos', 'bottom');

                // Multi profiles defaults
                const multiDefaults = ['720p', '480p', '360p'];
                document.querySelectorAll('input[name="multi_profile"]').forEach(cb => {{
                    cb.checked = multiDefaults.includes(cb.value);
                }});

                setVal('channel-rtmp', '');
                setChk('channel-output-drm-enabled', false);
                setVal('channel-output-drm-key', '');
                setVal('channel-output-drm-secret', '');
                setVal('channel-output-req-ua', '');
                setVal('channel-output-req-ref', '');
                setChk('channel-autorestart', true);

                handleLogoInput('');
                handleTextInput('');
                updateTextLivePreview();
            }} catch (err) {{
                console.error("openAddChannelModal error:", err);
            }}

            const m = document.getElementById('modal-channel');
            if (m) {{
                m.classList.remove('hidden');
                m.classList.add('flex');
            }}
        }}

        function editChannel(id) {{
            const c = currentChannels.find(x => String(x.id) === String(id));
            if (!c) {{
                showToast("لم يتم العثور على بيانات القناة", true);
                return;
            }}

            try {{
                const modalTitle = document.getElementById('modal-channel-title-text') || document.getElementById('modal-channel-title');
                if (modalTitle) modalTitle.textContent = i18n[currentLang].modal_edit_title;

                const setVal = (id, val) => {{
                    const el = document.getElementById(id);
                    if (el) el.value = (val !== undefined && val !== null) ? val : '';
                }};
                const setChk = (id, chk) => {{
                    const el = document.getElementById(id);
                    if (el) el.checked = Boolean(chk);
                }};

                setVal('channel-id', c.id);
                setVal('channel-name', c.name);
                setVal('channel-slug', c.slug);
                setVal('channel-category', c.category || 'عام');
                setVal('channel-epg-id', c.epg_id || '');
                setVal('channel-sort-order', c.sort_order !== undefined && c.sort_order !== null ? c.sort_order : 0);
                setVal('channel-source', c.source_url);
                setVal('channel-source-format', c.source_format || 'auto');
                setVal('channel-source-quality-policy', c.source_quality_policy || 'highest');
                const probeBoxEdit = document.getElementById('channel-probe-result');
                if (probeBoxEdit) {{
                    probeBoxEdit.classList.add('hidden');
                    probeBoxEdit.textContent = '';
                }}
                setVal('channel-drm-clearkey', c.drm_clearkey || '');
                setVal('channel-fallback-source', c.fallback_source_url || '');
                setVal('channel-user-agent', c.http_user_agent || '');
                setVal('channel-referer', c.http_referer || '');
                setVal('channel-origin', c.http_origin || '');
                setVal('channel-cookie', c.http_cookie || '');
                const chContEdit = document.getElementById('custom-headers-container');
                if (chContEdit) {{
                    chContEdit.innerHTML = '';
                    if (Array.isArray(c.custom_headers)) {{
                        c.custom_headers.forEach(h => {{
                            if (h && (h.key || h.value)) {{
                                addCustomHeaderRow(h.key, h.value);
                            }}
                        }});
                    }}
                }}
                setVal('channel-mode', c.transcode_mode || 'copy');
                handleTranscodeModeChange(c.transcode_mode || 'copy');
                setVal('channel-custom-width', (c.custom_width !== null && c.custom_width !== undefined) ? c.custom_width : '');
                setVal('channel-custom-height', (c.custom_height !== null && c.custom_height !== undefined) ? c.custom_height : '');
                setVal('channel-aspect-ratio', c.aspect_ratio_mode || 'pad');
                updateDimBadge();
                setVal('channel-buffer-duration', c.buffer_duration || '30');
                const bHintEdit = document.getElementById('channel-buffer-hint');
                if (bHintEdit) bHintEdit.innerText = (c.buffer_duration || '30') + ' ثانية';
                setChk('channel-ultra-buffer', Boolean(c.ultra_buffer));
                setChk('channel-p2p-enabled', c.p2p_enabled !== 0 && c.p2p_enabled !== false);
                setVal('channel-p2p-timeout', (c.p2p_peer_timeout_ms !== null && c.p2p_peer_timeout_ms !== undefined) ? c.p2p_peer_timeout_ms : '');
                setVal('channel-p2p-max-peers', (c.p2p_max_peers !== null && c.p2p_max_peers !== undefined) ? c.p2p_max_peers : '');
                setVal('channel-p2p-rollout', (c.p2p_rollout_percent !== null && c.p2p_rollout_percent !== undefined) ? c.p2p_rollout_percent : '');
                setVal('channel-audio-codec', c.audio_codec || 'aac');
                setVal('channel-voice-effect', c.voice_effect || 'none');
                setVal('channel-color-enhancement', c.color_enhancement || 'none');

                // Delogo & blur
                setChk('channel-enable-delogo', Boolean(c.enable_delogo));
                setVal('channel-delogo-x', (c.delogo_x !== null && c.delogo_x !== undefined) ? Math.max(2, c.delogo_x) : 2);
                setVal('channel-delogo-y', (c.delogo_y !== null && c.delogo_y !== undefined) ? Math.max(2, c.delogo_y) : 2);
                setVal('channel-delogo-w', c.delogo_w || 140);
                setVal('channel-delogo-h', c.delogo_h || 60);

                setChk('channel-enable-blur', Boolean(c.enable_blur));
                setVal('channel-blur-x', c.blur_x || 0);
                setVal('channel-blur-y', c.blur_y || 0);
                setVal('channel-blur-w', c.blur_w || 120);
                setVal('channel-blur-h', c.blur_h || 60);
                setVal('channel-blur-power', c.blur_power || 10);

                // Logo
                setVal('channel-logo', c.logo_url || '');
                setVal('channel-logo-mode', c.logo_mode || 'none');
                setVal('channel-logo-x', (c.logo_x !== null && c.logo_x !== undefined) ? c.logo_x : '');
                setVal('channel-logo-y', (c.logo_y !== null && c.logo_y !== undefined) ? c.logo_y : '');
                setVal('channel-logo-w', (c.logo_w !== null && c.logo_w !== undefined) ? c.logo_w : '');
                setVal('channel-logo-h', (c.logo_h !== null && c.logo_h !== undefined) ? c.logo_h : '');

                // Text overlay
                setVal('channel-overlay-text', c.overlay_text || '');
                setVal('channel-text-pos', c.text_position || 'top_right');
                setVal('channel-text-color', c.text_color || 'white');
                setVal('channel-text-size', c.text_size || '26');
                setChk('channel-text-shadow', Boolean(c.text_shadow));
                setVal('channel-shadow-color', c.shadow_color || '#000000');

                // Ticker marquee
                setChk('channel-ticker-enabled', Boolean(c.ticker_enabled));
                setVal('channel-ticker-text', c.ticker_text || '');
                setVal('channel-ticker-dir', c.ticker_direction || 'rtl');
                setVal('channel-ticker-speed', c.ticker_speed || '140');
                setVal('channel-ticker-pos', c.ticker_position || 'bottom');

                // Multi profiles
                const multiProfiles = c.multi_profiles || ['720p', '480p', '360p'];
                document.querySelectorAll('input[name="multi_profile"]').forEach(cb => {{
                    cb.checked = multiProfiles.includes(cb.value);
                }});

                setVal('channel-rtmp', c.rtmp_push_url || '');
                setChk('channel-output-drm-enabled', Boolean(c.output_drm_enabled));
                setVal('channel-output-drm-key', c.output_drm_key || '');
                setVal('channel-output-drm-secret', c.output_drm_secret || '');
                setVal('channel-output-req-ua', c.output_required_ua || '');
                setVal('channel-output-req-ref', c.output_required_referer || '');
                setChk('channel-autorestart', Boolean(c.auto_restart));

                handleLogoInput(c.logo_url || '');
                handleTextInput(c.overlay_text || '');
                updateTextLivePreview();
            }} catch (err) {{
                console.error("editChannel error:", err);
            }}

            const m = document.getElementById('modal-channel');
            if (m) {{
                m.classList.remove('hidden');
                m.classList.add('flex');
            }}
        }}

        async function saveChannel(e) {{
            e.preventDefault();
            const id = document.getElementById('channel-id').value;
            let logoUrl = document.getElementById('channel-logo').value.trim();
            let logoMode = document.getElementById('channel-logo-mode').value;
            if (logoUrl && logoMode === 'none') {{
                logoMode = 'fullscreen';
            }}

            const selectedProfiles = Array.from(document.querySelectorAll('input[name="multi_profile"]:checked')).map(el => el.value);

            const customHeaders = [];
            document.querySelectorAll('#custom-headers-container .custom-header-row').forEach(row => {{
                const k = (row.querySelector('.ch-key')?.value || '').trim();
                const v = (row.querySelector('.ch-val')?.value || '').trim();
                if (k) {{
                    customHeaders.push({{ key: k, value: v }});
                }}
            }});

            const payload = {{
                name: document.getElementById('channel-name').value,
                slug: document.getElementById('channel-slug').value,
                category: (document.getElementById('channel-category')?.value || 'عام').trim() || 'عام',
                epg_id: (document.getElementById('channel-epg-id')?.value || '').trim(),
                sort_order: parseInt(document.getElementById('channel-sort-order')?.value || '0') || 0,
                source_url: document.getElementById('channel-source').value,
                source_format: document.getElementById('channel-source-format')?.value || 'auto',
                source_quality_policy: document.getElementById('channel-source-quality-policy')?.value || 'highest',
                drm_clearkey: document.getElementById('channel-drm-clearkey').value.trim(),
                fallback_source_url: document.getElementById('channel-fallback-source').value.trim(),
                http_user_agent: (document.getElementById('channel-user-agent')?.value || '').trim(),
                http_referer: (document.getElementById('channel-referer')?.value || '').trim(),
                http_origin: (document.getElementById('channel-origin')?.value || '').trim(),
                http_cookie: (document.getElementById('channel-cookie')?.value || '').trim(),
                custom_headers: customHeaders,
                transcode_mode: document.getElementById('channel-mode').value,
                custom_width: document.getElementById('channel-custom-width').value !== '' ? parseInt(document.getElementById('channel-custom-width').value) : null,
                custom_height: document.getElementById('channel-custom-height').value !== '' ? parseInt(document.getElementById('channel-custom-height').value) : null,
                aspect_ratio_mode: document.getElementById('channel-aspect-ratio').value || 'pad',
                multi_profiles: selectedProfiles,
                buffer_duration: parseInt(document.getElementById('channel-buffer-duration').value || '30'),
                ultra_buffer: document.getElementById('channel-ultra-buffer').checked ? 1 : 0,
                p2p_enabled: document.getElementById('channel-p2p-enabled')?.checked ? 1 : 0,
                p2p_peer_timeout_ms: document.getElementById('channel-p2p-timeout')?.value !== '' ? parseInt(document.getElementById('channel-p2p-timeout').value) : null,
                p2p_max_peers: document.getElementById('channel-p2p-max-peers')?.value !== '' ? parseInt(document.getElementById('channel-p2p-max-peers').value) : null,
                p2p_rollout_percent: document.getElementById('channel-p2p-rollout')?.value !== '' ? parseInt(document.getElementById('channel-p2p-rollout').value) : null,
                audio_codec: document.getElementById('channel-audio-codec').value || 'aac',
                voice_effect: document.getElementById('channel-voice-effect').value || 'none',
                color_enhancement: document.getElementById('channel-color-enhancement').value || 'none',
                enable_delogo: document.getElementById('channel-enable-delogo').checked ? 1 : 0,
                delogo_x: Math.max(2, parseInt(document.getElementById('channel-delogo-x').value || '2')),
                delogo_y: Math.max(2, parseInt(document.getElementById('channel-delogo-y').value || '2')),
                delogo_w: Math.max(10, parseInt(document.getElementById('channel-delogo-w').value || '140')),
                delogo_h: Math.max(10, parseInt(document.getElementById('channel-delogo-h').value || '60')),
                enable_blur: document.getElementById('channel-enable-blur').checked ? 1 : 0,
                blur_x: parseInt(document.getElementById('channel-blur-x').value || '0'),
                blur_y: parseInt(document.getElementById('channel-blur-y').value || '0'),
                blur_w: parseInt(document.getElementById('channel-blur-w').value || '120'),
                blur_h: parseInt(document.getElementById('channel-blur-h').value || '60'),
                blur_power: parseInt(document.getElementById('channel-blur-power').value || '10'),
                logo_url: logoUrl,
                logo_mode: logoMode,
                logo_x: document.getElementById('channel-logo-x').value !== '' ? parseInt(document.getElementById('channel-logo-x').value) : null,
                logo_y: document.getElementById('channel-logo-y').value !== '' ? parseInt(document.getElementById('channel-logo-y').value) : null,
                logo_w: document.getElementById('channel-logo-w')?.value !== '' ? parseInt(document.getElementById('channel-logo-w').value) : null,
                logo_h: document.getElementById('channel-logo-h')?.value !== '' ? parseInt(document.getElementById('channel-logo-h').value) : null,
                overlay_text: document.getElementById('channel-overlay-text').value.trim(),
                text_position: document.getElementById('channel-text-pos').value,
                text_color: document.getElementById('channel-text-color').value,
                text_size: parseInt(document.getElementById('channel-text-size').value || '26'),
                text_shadow: document.getElementById('channel-text-shadow').checked ? 1 : 0,
                shadow_color: document.getElementById('channel-shadow-color').value || '#000000',
                ticker_enabled: document.getElementById('channel-ticker-enabled').checked ? 1 : 0,
                ticker_text: document.getElementById('channel-ticker-text').value.trim(),
                ticker_direction: document.getElementById('channel-ticker-dir').value,
                ticker_speed: document.getElementById('channel-ticker-speed').value,
                ticker_position: document.getElementById('channel-ticker-pos').value,
                rtmp_push_url: document.getElementById('channel-rtmp').value.trim(),
                output_drm_enabled: document.getElementById('channel-output-drm-enabled')?.checked ? 1 : 0,
                output_drm_key: (document.getElementById('channel-output-drm-key')?.value || '').trim(),
                output_drm_secret: (document.getElementById('channel-output-drm-secret')?.value || '').trim(),
                output_required_ua: (document.getElementById('channel-output-req-ua')?.value || '').trim(),
                output_required_referer: (document.getElementById('channel-output-req-ref')?.value || '').trim(),
                auto_restart: document.getElementById('channel-autorestart').checked ? 1 : 0
            }};

            const url = id ? `/api/channels/${{id}}` : '/api/channels';
            const method = id ? 'PUT' : 'POST';

            const res = await fetch(url, {{
                method: method,
                headers: {{ 'Content-Type': 'application/json' }},
                body: JSON.stringify(payload)
            }});

            if (res.ok) {{
                closeModal('modal-channel');
                showToast(i18n[currentLang].channel_saved);
                loadChannels();
            }} else {{
                const err = await res.json();
                showToast(err.detail || "خطأ أثناء حفظ القناة", true);
            }}
        }}

        async function probeChannelSource() {{
            const sourceUrl = (document.getElementById('channel-source')?.value || '').trim();
            const outBox = document.getElementById('channel-probe-result');
            if (!sourceUrl) {{
                showToast("يرجى إدخال رابط المصدر أولاً لفحصه", true);
                return;
            }}
            const btn = document.getElementById('btn-probe-source');
            if (btn) btn.disabled = true;
            if (outBox) {{
                outBox.classList.remove('hidden');
                outBox.textContent = "⏳ جاري فحص جودات ومسارات الرابط...";
            }}
            const customHeaders = [];
            document.querySelectorAll('#custom-headers-container .custom-header-row').forEach(row => {{
                const k = (row.querySelector('.ch-key')?.value || '').trim();
                const v = (row.querySelector('.ch-val')?.value || '').trim();
                if (k) customHeaders.push({{ key: k, value: v }});
            }});
            try {{
                const res = await fetch('/api/channels/probe', {{
                    method: 'POST',
                    headers: {{ 'Content-Type': 'application/json' }},
                    body: JSON.stringify({{
                        source_url: sourceUrl,
                        source_format: document.getElementById('channel-source-format')?.value || 'auto',
                        source_quality_policy: document.getElementById('channel-source-quality-policy')?.value || 'highest',
                        drm_clearkey: (document.getElementById('channel-drm-clearkey')?.value || '').trim(),
                        http_user_agent: (document.getElementById('channel-user-agent')?.value || '').trim(),
                        http_referer: (document.getElementById('channel-referer')?.value || '').trim(),
                        http_origin: (document.getElementById('channel-origin')?.value || '').trim(),
                        http_cookie: (document.getElementById('channel-cookie')?.value || '').trim(),
                        custom_headers: customHeaders
                    }})
                }});
                const data = await res.json();
                if (res.ok && data.success) {{
                    const list = (data.variants || []).map(v => `${{v.width || '?'}}x${{v.height || '?'}}${{v.bandwidth ? ' (' + Math.round(v.bandwidth / 1000) + 'k)' : ''}}`).join(' | ');
                    if (outBox) {{
                        outBox.textContent = `✓ المختار للبث: ${{data.selected_width || '?'}}x${{data.selected_height || '?'}} | الصوت: ${{data.has_audio ? 'موجود' : 'لا يوجد'}}${{list ? ' | المتوفر بالرابط: ' + list : ''}}`;
                    }}
                    showToast(`✓ الدقة المختارة: ${{data.selected_width || '?'}}x${{data.selected_height || '?'}}`);
                }} else {{
                    if (outBox) outBox.textContent = "⚠️ " + (data.detail || "فشل فحص الرابط");
                    showToast(data.detail || "فشل فحص الرابط", true);
                }}
            }} catch (e) {{
                if (outBox) outBox.textContent = "⚠️ خطأ بالاتصال: " + e.message;
            }} finally {{
                if (btn) btn.disabled = false;
            }}
        }}

        let currentPlayerBufferTarget = 30;
        let playerBufferInterval = null;

        function setPlayerBufferPreset(sec) {{
            currentPlayerBufferTarget = sec;
            const manInput = document.getElementById('player-manual-buffer-val');
            if (manInput) manInput.value = sec;
            ['15', '30', '60', '120'].forEach(b => {{
                const el = document.getElementById('btn-buf-' + b);
                if (el) {{
                    if (parseInt(b) === sec) {{
                        el.className = "px-2.5 py-1 rounded-lg text-[11px] font-semibold bg-cyan-600 text-white border border-cyan-400 shadow-sm transition";
                    }} else {{
                        el.className = "px-2.5 py-1 rounded-lg text-[11px] font-semibold bg-slate-800 text-slate-300 hover:text-white border border-slate-700 hover:border-cyan-500 transition";
                    }}
                }}
            }});

            if (hlsPlayerInstance) {{
                hlsPlayerInstance.config.maxBufferLength = sec;
                hlsPlayerInstance.config.maxMaxBufferLength = sec * 2;
                if (sec >= 60) {{
                    hlsPlayerInstance.config.lowLatencyMode = false;
                    hlsPlayerInstance.config.liveSyncDurationCount = 4;
                }} else if (sec === 15) {{
                    hlsPlayerInstance.config.lowLatencyMode = true;
                    hlsPlayerInstance.config.liveSyncDurationCount = 2;
                }} else {{
                    hlsPlayerInstance.config.lowLatencyMode = false;
                    hlsPlayerInstance.config.liveSyncDurationCount = 3;
                }}
            }}
        }}

        function updatePlayerBufferMeter() {{
            const video = document.getElementById('preview-video');
            const bar = document.getElementById('player-buffer-bar');
            const secEl = document.getElementById('player-buffer-seconds');
            const statusEl = document.getElementById('player-buffer-status');
            if (!video || !bar || !secEl || !statusEl) return;

            let bufferedSec = 0;
            const curTime = video.currentTime;
            if (video.buffered && video.buffered.length > 0) {{
                for (let i = 0; i < video.buffered.length; i++) {{
                    const start = video.buffered.start(i);
                    const end = video.buffered.end(i);
                    if (curTime >= start && curTime <= end) {{
                        bufferedSec = end - curTime;
                        break;
                    }} else if (end > curTime) {{
                        bufferedSec = end - curTime;
                        break;
                    }}
                }}
            }}

            secEl.textContent = `${{bufferedSec.toFixed(1)}} ثانية`;
            const pct = Math.min(100, Math.max(0, (bufferedSec / currentPlayerBufferTarget) * 100));
            bar.style.width = `${{pct}}%`;

            if (bufferedSec < 3) {{
                statusEl.textContent = "بافر حرج ⚠️";
                statusEl.className = "text-[11px] font-mono text-rose-400 bg-rose-500/10 px-2 py-0.5 rounded border border-rose-500/20";
            }} else if (bufferedSec < 10) {{
                statusEl.textContent = "جاري التحميل ⏳";
                statusEl.className = "text-[11px] font-mono text-amber-400 bg-amber-500/10 px-2 py-0.5 rounded border border-amber-500/20";
            }} else {{
                statusEl.textContent = "ممتاز ومستقر ✓";
                statusEl.className = "text-[11px] font-mono text-emerald-400 bg-emerald-500/10 px-2 py-0.5 rounded border border-emerald-500/20";
            }}
        }}

        let previewP2PTimer = null;

        async function previewChannel(slug, name) {{
            document.getElementById('player-title').textContent = name;
            const origin = getBaseUrl();
            const publicUrl = `${{origin}}/live/${{slug}}/index.m3u8`;
            const playbackUrl = `${{window.location.origin}}/live/${{encodeURIComponent(slug)}}/index.m3u8`;
            document.getElementById('player-stream-url').value = publicUrl;

            // Load channel custom buffer_duration if set
            const ch = currentChannels.find(x => x.slug === slug);
            const targetBuf = (ch && ch.buffer_duration) ? parseInt(ch.buffer_duration) : 30;
            setPlayerBufferPreset(targetBuf);

            const video = document.getElementById('preview-video');
            const errBox = document.getElementById('player-error');
            const resBadge = document.getElementById('player-resolution-badge');
            if (resBadge) {{
                resBadge.classList.add('hidden');
                resBadge.textContent = '';
            }}
            const syncResBadge = () => {{
                if (resBadge && video && video.videoWidth && video.videoHeight) {{
                    resBadge.textContent = `${{video.videoWidth}}x${{video.videoHeight}}`;
                    resBadge.classList.remove('hidden');
                }}
            }};
            video.onloadedmetadata = syncResBadge;
            video.onresize = syncResBadge;
            errBox.classList.add('hidden');
            video.muted = true;

            if (playerBufferInterval) {{
                clearInterval(playerBufferInterval);
                playerBufferInterval = null;
            }}
            if (previewP2PTimer) {{
                clearInterval(previewP2PTimer);
                previewP2PTimer = null;
            }}

            if (hlsPlayerInstance) {{
                hlsPlayerInstance.destroy();
                hlsPlayerInstance = null;
            }}

            document.getElementById('modal-player').classList.remove('hidden');
            document.getElementById('modal-player').classList.add('flex');

            let p2pCfg = null;
            try {{
                const cfgRes = await fetch(`/api/p2p/config/${{encodeURIComponent(slug)}}`);
                if (cfgRes.ok) p2pCfg = await cfgRes.json();
            }} catch (_) {{}}

            let HlsCtor = window.Hls;
            let p2pOpts = undefined;
            let pP2P = 0, pHTTP = 0, pFB = 0, pPE = 0, pSE = 0, curQ = 'default';

            if (p2pCfg && p2pCfg.enabled && window.Hls) {{
                try {{
                    const mod = await import("p2p-media-loader-hlsjs");
                    if (mod && mod.HlsJsP2PEngine && mod.HlsJsP2PEngine.isSupported()) {{
                        HlsCtor = mod.HlsJsP2PEngine.injectMixin(window.Hls);
                        p2pOpts = {{
                            core: {{
                                swarmId: p2pCfg.swarm_id,
                                announceTrackers: p2pCfg.trackers,
                                simultaneousP2PDownloads: p2pCfg.simultaneous_p2p_downloads || 3,
                                p2pNotReceivingBytesTimeoutMs: p2pCfg.peer_timeout_ms || 3500,
                                cachedSegmentsCount: p2pCfg.cached_segments_count || 60,
                                cachedSegmentExpiration: (p2pCfg.cache_ttl_sec || 120) * 1000,
                                rtcConfig: {{ iceServers: p2pCfg.ice_servers || [] }}
                            }},
                            onHlsJsCreated(hls) {{
                                if (hls.p2pEngine && hls.p2pEngine.addEventListener) {{
                                    const eng = hls.p2pEngine;
                                    eng.addEventListener("onPeerError", () => {{ pPE += 1; }});
                                    eng.addEventListener("onSegmentError", () => {{ pSE += 1; pFB += 1; }});
                                    eng.addEventListener("onChunkDownloaded", (bytesLength, downloadSource) => {{
                                        if (downloadSource === "p2p") pP2P += bytesLength;
                                        else pHTTP += bytesLength;
                                    }});
                                }}
                            }}
                        }};
                        previewP2PTimer = setInterval(() => {{
                            if (pP2P === 0 && pHTTP === 0 && pFB === 0 && pPE === 0 && pSE === 0) return;
                            const body = {{ slug, quality: curQ, p2p_bytes: pP2P, http_bytes: pHTTP, fallbacks: pFB, p2p_errors: pPE, segment_errors: pSE }};
                            pP2P = pHTTP = pFB = pPE = pSE = 0;
                            fetch('/api/p2p/telemetry', {{
                                method: 'POST',
                                headers: {{ 'Content-Type': 'application/json' }},
                                body: JSON.stringify(body)
                            }}).catch(() => {{}});
                        }}, 5000);
                    }}
                }} catch (e) {{
                    console.warn("P2P preview fallback to HTTP:", e);
                }}
            }}

            if (HlsCtor && HlsCtor.isSupported()) {{
                const hlsOpts = {{
                    enableWorker: true,
                    lowLatencyMode: false,
                    liveSyncDurationCount: 3,
                    liveMaxLatencyDurationCount: 8,
                    maxBufferLength: currentPlayerBufferTarget,
                    maxMaxBufferLength: currentPlayerBufferTarget * 2,
                    backBufferLength: 30,
                    manifestLoadingMaxRetry: 10,
                    manifestLoadingRetryDelay: 1000
                }};
                if (p2pOpts) hlsOpts.p2p = p2pOpts;
                hlsPlayerInstance = new HlsCtor(hlsOpts);
                hlsPlayerInstance.on(Hls.Events.LEVEL_SWITCHED, (_, data) => {{
                    const lvl = hlsPlayerInstance.levels && hlsPlayerInstance.levels[data.level];
                    if (lvl && lvl.height) curQ = lvl.height + 'p';
                }});
                hlsPlayerInstance.on(Hls.Events.ERROR, function (event, data) {{
                    if (data.fatal) {{
                        switch (data.type) {{
                            case Hls.ErrorTypes.NETWORK_ERROR:
                                hlsPlayerInstance.startLoad();
                                break;
                            case Hls.ErrorTypes.MEDIA_ERROR:
                                hlsPlayerInstance.recoverMediaError();
                                break;
                            default:
                                errBox.classList.remove('hidden');
                                break;
                        }}
                    }}
                }});

                hlsPlayerInstance.loadSource(playbackUrl);
                hlsPlayerInstance.attachMedia(video);
                hlsPlayerInstance.on(Hls.Events.MANIFEST_PARSED, function () {{
                    errBox.classList.add('hidden');
                    video.play().catch(e => console.log("Autoplay:", e));
                }});
            }} else if (video.canPlayType('application/vnd.apple.mpegurl')) {{
                video.src = playbackUrl;
                video.play().catch(e => console.log("Autoplay:", e));
            }}

            playerBufferInterval = setInterval(updatePlayerBufferMeter, 500);
        }}

        function closePlayerModal() {{
            const video = document.getElementById('preview-video');
            video.pause();
            if (playerBufferInterval) {{
                clearInterval(playerBufferInterval);
                playerBufferInterval = null;
            }}
            if (previewP2PTimer) {{
                clearInterval(previewP2PTimer);
                previewP2PTimer = null;
            }}
            if (hlsPlayerInstance) {{
                hlsPlayerInstance.destroy();
                hlsPlayerInstance = null;
            }}
            closeModal('modal-player');
        }}

        async function showLogs(id, name) {{
            document.getElementById('logs-title').textContent = `سجل القناة: ${{name}}`;
            const box = document.getElementById('logs-content');
            box.textContent = "جاري جلب السجلات الأخيرة...";
            document.getElementById('modal-logs').classList.remove('hidden');
            document.getElementById('modal-logs').classList.add('flex');

            try {{
                const res = await fetch(`/api/channels/${{id}}/logs`);
                const data = await res.json();
                box.textContent = data.logs || "لا توجد سجلات بعد.";
            }} catch (e) {{
                box.textContent = "خطأ في قراءة ملف السجلات.";
            }}
        }}

        function openM3UModal() {{
            const origin = getBaseUrl();
            const inputEl = document.getElementById('m3u-server-url');
            if (inputEl) inputEl.value = `${{origin}}/playlist.m3u`;
            const epgEl = document.getElementById('m3u-epg-url');
            if (epgEl) epgEl.value = `${{origin}}/xmltv.php`;
            document.getElementById('m3u-download-link').href = `${{origin}}/playlist.m3u`;
            document.getElementById('modal-m3u').classList.remove('hidden');
            document.getElementById('modal-m3u').classList.add('flex');
        }}

        let schedulerEventsList = [];
        let schedulerGmtOffset = 3;

        function getSchedulerNowStr() {{
            const tzSel = document.getElementById('scheduler-tz-select');
            const offset = parseInt(tzSel ? tzSel.value : String(schedulerGmtOffset)) || 0;
            const now = new Date();
            const utc = now.getTime() + (now.getTimezoneOffset() * 60000);
            const d = new Date(utc + (3600000 * offset));
            const pad = (n) => String(n).padStart(2, '0');
            return `${{d.getFullYear()}}-${{pad(d.getMonth() + 1)}}-${{pad(d.getDate())}} ${{pad(d.getHours())}}:${{pad(d.getMinutes())}}`;
        }}

        async function loadSchedulerEvents() {{
            try {{
                const res = await fetch('/api/scheduler/events');
                if (res.status === 401) {{
                    window.location.href = '/login';
                    return;
                }}
                const data = await res.json();
                schedulerEventsList = Array.isArray(data) ? data : (data.events || []);
                if (data && !Array.isArray(data) && data.timezone_offset !== undefined) {{
                    schedulerGmtOffset = parseInt(data.timezone_offset) || 3;
                    const tzSel = document.getElementById('scheduler-tz-select');
                    if (tzSel) tzSel.value = String(schedulerGmtOffset);
                }}
                renderSchedulerEvents(schedulerEventsList);
                updateSchedulerClock();
            }} catch(e) {{
                console.error("Scheduler error:", e);
            }}
        }}

        function updateSchedulerClock() {{
            const tzSel = document.getElementById('scheduler-tz-select');
            const clockEl = document.getElementById('scheduler-live-clock');
            if (!clockEl) return;
            const offset = parseInt(tzSel ? tzSel.value : String(schedulerGmtOffset)) || 0;
            const now = new Date();
            const utc = now.getTime() + (now.getTimezoneOffset() * 60000);
            const targetDate = new Date(utc + (3600000 * offset));
            clockEl.textContent = targetDate.toLocaleTimeString('en-GB') + ` (GMT${{offset >= 0 ? '+' : ''}}${{offset}})`;
        }}
        setInterval(updateSchedulerClock, 1000);

        function renderSchedulerEvents(events) {{
            const tbody = document.getElementById('scheduler-tbody');
            if (!tbody) return;
            if (!events || events.length === 0) {{
                tbody.innerHTML = `<tr><td colspan="7" class="px-6 py-8 text-center text-slate-500 text-xs">لا توجد فعاليات مجدولة حالياً. اضغط "إضافة حدث مجدول جديد" لبرمجة مباراة أو حدث قادم.</td></tr>`;
                return;
            }}

            const nowStr = getSchedulerNowStr();
            tbody.innerHTML = events.map(ev => {{
                const targetCh = currentChannels.find(c => c.id === ev.channel_id);
                const chName = ev.channel_name || (targetCh ? targetCh.name : `قناة #${{ev.channel_id}}`);
                
                const sTime = String(ev.start_time || '').replace('T', ' ').slice(0, 16);
                const eTime = String(ev.end_time || '').replace('T', ' ').slice(0, 16);
                const isActive = Boolean(sTime && eTime && sTime <= nowStr && nowStr <= eTime);
                const isPast = Boolean(eTime && nowStr > eTime);
                
                let statusBadge = '';
                if (isActive) {{
                    statusBadge = `<span class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-full text-xs font-bold bg-emerald-500/20 text-emerald-400 border border-emerald-500/30"><span class="w-2 h-2 rounded-full bg-emerald-400 pulse-live"></span> جاري البث الآن</span>`;
                }} else if (isPast) {{
                    statusBadge = `<span class="inline-flex items-center gap-1 px-2 py-0.5 rounded text-[11px] bg-slate-800 text-slate-400 border border-slate-700">انتهى البث</span>`;
                }} else {{
                    statusBadge = `<span class="inline-flex items-center gap-1 px-2.5 py-1 rounded-full text-xs font-semibold bg-purple-500/20 text-purple-300 border border-purple-500/30">⏳ مجدول قريباً</span>`;
                }}

                const rawSource = String(ev.source_url || '');
                const cleanSource = rawSource.length > 30 ? rawSource.substring(0, 27) + '...' : rawSource;

                return `
                    <tr class="hover:bg-slate-900/40 transition">
                        <td class="px-6 py-4 font-bold text-white">${{escapeHtml(ev.title)}}</td>
                        <td class="px-6 py-4">
                            <span class="px-2.5 py-1 rounded-lg text-xs font-semibold bg-purple-950/40 text-purple-300 border border-purple-500/30">${{escapeHtml(chName)}}</span>
                        </td>
                        <td class="px-6 py-4 font-mono text-xs text-slate-300">${{escapeHtml(sTime)}}</td>
                        <td class="px-6 py-4 font-mono text-xs text-slate-300">${{escapeHtml(eTime)}}</td>
                        <td class="px-6 py-4 font-mono text-xs text-slate-400 max-w-[200px] truncate" title="${{escapeHtml(rawSource)}}">${{escapeHtml(cleanSource)}}</td>
                        <td class="px-6 py-4">${{statusBadge}}</td>
                        <td class="px-6 py-4 text-center">
                            <button onclick="deleteSchedulerEvent(${{Number(ev.id)}})" title="حذف الحدث المجدول" class="p-1.5 rounded-lg bg-red-600/20 hover:bg-red-600/30 text-red-400 border border-red-500/30 transition">
                                <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16"/></svg>
                            </button>
                        </td>
                    </tr>
                `;
            }}).join('');
        }}

        function openAddSchedulerModal() {{
            const sel = document.getElementById('scheduler-channel-id');
            sel.innerHTML = currentChannels.map(c => `<option value="${{Number(c.id)}}">${{escapeHtml(c.name)}} (/${{escapeHtml(c.slug)}})</option>`).join('');
            
            document.getElementById('scheduler-event-id').value = '';
            document.getElementById('scheduler-title').value = '';
            document.getElementById('scheduler-source').value = '';
            
            const offset = parseInt(document.getElementById('scheduler-tz-select')?.value || String(schedulerGmtOffset)) || 0;
            const nowUtc = new Date();
            const localTzNow = new Date(nowUtc.getTime() + (nowUtc.getTimezoneOffset() * 60000) + (3600000 * offset));
            const future = new Date(localTzNow.getTime() + (2 * 3600000));
            const pad = (n) => String(n).padStart(2, '0');
            const toIsoLocal = (d) => `${{d.getFullYear()}}-${{pad(d.getMonth() + 1)}}-${{pad(d.getDate())}}T${{pad(d.getHours())}}:${{pad(d.getMinutes())}}`;
            
            document.getElementById('scheduler-start').value = toIsoLocal(localTzNow);
            document.getElementById('scheduler-end').value = toIsoLocal(future);

            document.getElementById('modal-scheduler').classList.remove('hidden');
            document.getElementById('modal-scheduler').classList.add('flex');
        }}

        async function saveSchedulerEvent(e) {{
            e.preventDefault();
            const payload = {{
                channel_id: parseInt(document.getElementById('scheduler-channel-id').value),
                title: document.getElementById('scheduler-title').value.trim(),
                source_url: document.getElementById('scheduler-source').value.trim(),
                start_time: document.getElementById('scheduler-start').value,
                end_time: document.getElementById('scheduler-end').value
            }};

            const res = await fetch('/api/scheduler/events', {{
                method: 'POST',
                headers: {{ 'Content-Type': 'application/json' }},
                body: JSON.stringify(payload)
            }});

            if (res.ok) {{
                closeModal('modal-scheduler');
                showToast("✓ تم حفظ الحدث المجدول بنجاح!");
                loadSchedulerEvents();
            }} else {{
                const err = await res.json();
                showToast(err.detail || "خطأ في حفظ الحدث المجدول", true);
            }}
        }}

        async function deleteSchedulerEvent(id) {{
            if (!confirm("هل أنت متأكد من حذف هذا الحدث المجدول؟")) return;
            const res = await fetch(`/api/scheduler/events/${{id}}`, {{ method: 'DELETE' }});
            if (res.ok) {{
                showToast("✓ تم حذف الحدث المجدول");
                loadSchedulerEvents();
            }} else {{
                showToast("خطأ أثناء حذف الحدث", true);
            }}
        }}

        async function saveSchedulerTimezone(tz) {{
            const parsed = parseInt(tz);
            schedulerGmtOffset = isNaN(parsed) ? 3 : parsed;
            try {{
                const res = await fetch('/api/scheduler/settings', {{
                    method: 'POST',
                    headers: {{ 'Content-Type': 'application/json' }},
                    body: JSON.stringify({{ timezone_offset: schedulerGmtOffset }})
                }});
                if (res.ok) {{
                    showToast(`✓ تم تحديث توقيت اللوحة إلى GMT${{schedulerGmtOffset >= 0 ? '+' : ''}}${{schedulerGmtOffset}}`);
                    updateSchedulerClock();
                    loadSchedulerEvents();
                }}
            }} catch(e) {{
                showToast("خطأ في تحديث التوقيت", true);
            }}
        }}

        function copyUserM3u(btn) {{
            const token = btn.getAttribute('data-token') || '';
            const origin = getBaseUrl();
            navigator.clipboard.writeText(`${{origin}}/playlist.m3u?token=${{encodeURIComponent(token)}}`).then(() => showToast('تم نسخ رابط القائمة الشخصي!'));
        }}

        let currentUsers = [];

        async function loadUsers() {{
            try {{
                const res = await fetch('/api/users');
                const users = await res.json();
                currentUsers = Array.isArray(users) ? users : [];
                const tbody = document.getElementById('users-tbody');

                tbody.innerHTML = currentUsers.map(u => {{
                    const uid = Number(u.id);
                    const tok = String(u.token || '');
                    const isAdminMain = u.username === 'admin';
                    const isActive = u.status === 'active';
                    const nextStatus = isActive ? 'disabled' : 'active';
                    const maxConns = Number(u.max_connections || 0);
                    const activeConns = Number(u.active_connections || 0);
                    const expLabel = u.exp_date ? escapeHtml(u.exp_date) : 'مفتوح';
                    const expiredBadge = (isActive && u.is_valid === false) ? '<span class="ml-1 px-1.5 py-0.5 rounded bg-red-500/20 text-red-400 text-[10px]">منتهي</span>' : '';
                    return `
                    <tr class="hover:bg-slate-900/40 transition">
                        <td class="px-4 py-4 font-bold text-white">${{escapeHtml(u.username)}}</td>
                        <td class="px-4 py-4">
                            <span class="px-2 py-0.5 rounded text-xs font-semibold ${{u.role === 'admin' ? 'bg-purple-500/20 text-purple-400 border border-purple-500/30' : 'bg-blue-500/20 text-blue-400 border border-blue-500/30'}}">${{escapeHtml(String(u.role || 'viewer').toUpperCase())}}</span>
                        </td>
                        <td class="px-4 py-4">
                            <span class="text-xs font-semibold ${{isActive ? 'text-emerald-400' : 'text-red-400'}}">${{escapeHtml(u.status)}}</span>${{expiredBadge}}
                        </td>
                        <td class="px-4 py-4 text-xs text-slate-300">
                            <div>الانتهاء: <span class="font-mono text-slate-200">${{expLabel}}</span></div>
                            <div class="text-[11px] text-slate-400">الاتصالات: <span class="font-mono text-cyan-300">${{activeConns}} / ${{maxConns > 0 ? maxConns : '∞'}}</span></div>
                        </td>
                        <td class="px-4 py-4 font-mono text-xs text-slate-400">
                            <div class="flex items-center gap-2">
                                <span>${{escapeHtml(tok.substring(0, 10))}}...</span>
                                <button data-token="${{escapeHtml(tok)}}" onclick="copyUserM3u(this)" class="text-xs text-brand-400 hover:underline">نسخ M3U</button>
                                <button onclick="regenerateUserToken(${{uid}})" title="تجديد التوكن" class="text-[11px] text-amber-400 hover:underline">تجديد</button>
                            </div>
                        </td>
                        <td class="px-4 py-4 text-center">
                            <div class="flex items-center justify-center gap-1.5">
                                <button onclick="openEditUserModal(${{uid}})" title="تعديل الصلاحيات والاشتراك" class="px-2 py-1 rounded-lg bg-slate-800 hover:bg-slate-700 text-slate-200 border border-slate-700 text-[11px]">تعديل</button>
                                ${{!isAdminMain ? `
                                    <button onclick="toggleUserStatus(${{uid}}, '${{nextStatus}}')" class="px-2 py-1 rounded-lg ${{isActive ? 'bg-amber-600/20 text-amber-300 border-amber-500/30' : 'bg-emerald-600/20 text-emerald-300 border-emerald-500/30'}} border text-[11px]">${{isActive ? 'تعطيل' : 'تفعيل'}}</button>
                                    <button onclick="deleteUser(${{uid}})" class="p-1.5 rounded-lg bg-red-600/20 hover:bg-red-600/30 text-red-400 border border-red-500/30 transition">
                                        <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16"/></svg>
                                    </button>
                                ` : '<span class="text-[11px] text-slate-500">محمي</span>'}}
                            </div>
                        </td>
                    </tr>
                `;
                }}).join('');
            }} catch (e) {{
                console.error("Load users error:", e);
            }}
        }}

        function openAddUserModal() {{
            document.getElementById('user-edit-id').value = '';
            const un = document.getElementById('user-username');
            un.value = '';
            un.disabled = false;
            const pw = document.getElementById('user-password');
            pw.value = '';
            pw.required = true;
            document.getElementById('user-password-hint').classList.add('hidden');
            document.getElementById('user-role').value = 'viewer';
            document.getElementById('user-role').disabled = false;
            document.getElementById('user-exp-date').value = '';
            document.getElementById('user-max-conns').value = '0';
            document.getElementById('modal-user-title').textContent = i18n[currentLang].add_user_title || 'إنشاء مستخدم جديد';
            document.getElementById('user-submit-btn').textContent = i18n[currentLang].create_user_btn || 'إنشاء الحساب';
            document.getElementById('modal-user').classList.remove('hidden');
            document.getElementById('modal-user').classList.add('flex');
        }}

        function openEditUserModal(id) {{
            const u = currentUsers.find(x => Number(x.id) === Number(id));
            if (!u) return;
            document.getElementById('user-edit-id').value = String(u.id);
            const un = document.getElementById('user-username');
            un.value = u.username || '';
            un.disabled = true;
            const pw = document.getElementById('user-password');
            pw.value = '';
            pw.required = false;
            document.getElementById('user-password-hint').classList.remove('hidden');
            const roleSel = document.getElementById('user-role');
            roleSel.value = u.role || 'viewer';
            roleSel.disabled = (u.username === 'admin');
            document.getElementById('user-exp-date').value = u.exp_date || '';
            document.getElementById('user-max-conns').value = String(u.max_connections || 0);
            document.getElementById('modal-user-title').textContent = 'تعديل اشتراك المستخدم: ' + u.username;
            document.getElementById('user-submit-btn').textContent = 'حفظ التعديلات';
            document.getElementById('modal-user').classList.remove('hidden');
            document.getElementById('modal-user').classList.add('flex');
        }}

        async function saveUser(e) {{
            e.preventDefault();
            const editId = document.getElementById('user-edit-id').value.trim();
            const payload = {{
                role: document.getElementById('user-role').value,
                exp_date: document.getElementById('user-exp-date').value.trim(),
                max_connections: parseInt(document.getElementById('user-max-conns').value || '0') || 0
            }};
            const pwd = document.getElementById('user-password').value;
            if (pwd) payload.password = pwd;

            let url = '/api/users';
            let method = 'POST';
            if (editId) {{
                url = `/api/users/${{editId}}`;
                method = 'PUT';
            }} else {{
                payload.username = document.getElementById('user-username').value;
                payload.password = pwd;
            }}

            const res = await fetch(url, {{
                method,
                headers: {{ 'Content-Type': 'application/json' }},
                body: JSON.stringify(payload)
            }});
            if (res.ok) {{
                closeModal('modal-user');
                showToast(editId ? "تم تحديث بيانات المستخدم بنجاح" : i18n[currentLang].user_saved);
                loadUsers();
            }} else {{
                const err = await res.json();
                showToast(err.detail || "خطأ أثناء حفظ المستخدم", true);
            }}
        }}

        async function toggleUserStatus(id, nextStatus) {{
            const res = await fetch(`/api/users/${{id}}`, {{
                method: 'PUT',
                headers: {{ 'Content-Type': 'application/json' }},
                body: JSON.stringify({{ status: nextStatus }})
            }});
            if (res.ok) {{
                showToast(nextStatus === 'active' ? "تم تفعيل الحساب" : "تم تعطيل الحساب");
                loadUsers();
            }} else {{
                const err = await res.json().catch(() => ({{}}));
                showToast(err.detail || "فشل تحديث الحالة", true);
            }}
        }}

        async function regenerateUserToken(id) {{
            if (!confirm("هل تريد توليد رمز Token جديد لهذا المستخدم؟ سيتوقف الرابط القديم فوراً.")) return;
            const res = await fetch(`/api/users/${{id}}/regenerate-token`, {{ method: 'POST' }});
            if (res.ok) {{
                showToast("✓ تم تجديد التوكن بنجاح!");
                loadUsers();
            }} else {{
                showToast("فشل تجديد التوكن", true);
            }}
        }}

        async function deleteUser(id) {{
            if (!confirm("هل أنت متأكد من حذف هذا المستخدم؟")) return;
            const res = await fetch(`/api/users/${{id}}`, {{ method: 'DELETE' }});
            if (res.ok) {{
                showToast(i18n[currentLang].user_deleted);
                loadUsers();
            }} else {{
                showToast("فشل حذف المستخدم", true);
            }}
        }}

        async function installSystemdService() {{
            const out = document.getElementById('service-output');
            out.classList.remove('hidden');
            out.textContent = "جاري فحص الصلاحيات وإنشاء ملف الخدمة iptv-panel.service...";

            try {{
                const res = await fetch('/api/system/install-service', {{ method: 'POST' }});
                const data = await res.json();
                out.textContent = data.message;
            }} catch (e) {{
                out.textContent = "حدث خطأ أثناء محاولة تثبيت الخدمة: " + e;
            }}
        }}

        async function changeAdminPassword(e) {{
            e.preventDefault();
            const p1 = document.getElementById('new-password').value;
            const p2 = document.getElementById('confirm-password').value;
            if (p1 !== p2) {{
                showToast("كلمات المرور غير متطابقة", true);
                return;
            }}
            const res = await fetch('/api/system/change-password', {{
                method: 'POST',
                headers: {{ 'Content-Type': 'application/json' }},
                body: JSON.stringify({{ password: p1 }})
            }});
            if (res.ok) {{
                showToast(i18n[currentLang].password_changed);
                document.getElementById('new-password').value = '';
                document.getElementById('confirm-password').value = '';
            }} else {{
                showToast("فشل تغيير كلمة المرور", true);
            }}
        }}

        function updateCloudflareBadges(cfStatus) {{
            const bannerBadge = document.getElementById('banner-cf-status');
            const pillBadge = document.getElementById('cf-tunnel-status-pill');
            let text = 'Cloudflare: غير مفعّل';
            let cls = 'px-2.5 py-1 rounded-full text-[11px] font-bold bg-slate-800 text-slate-400 border border-slate-700';
            if (cfStatus && cfStatus.configured) {{
                if (cfStatus.running) {{
                    text = `Cloudflare: متصل (PID ${{cfStatus.pid || '-'}})`;
                    cls = 'px-2.5 py-1 rounded-full text-[11px] font-bold bg-emerald-500/20 text-emerald-400 border border-emerald-500/30';
                }} else {{
                    text = 'Cloudflare: متوقف';
                    cls = 'px-2.5 py-1 rounded-full text-[11px] font-bold bg-amber-500/20 text-amber-300 border border-amber-500/30';
                }}
            }}
            if (bannerBadge) {{
                bannerBadge.textContent = text;
                bannerBadge.className = cls;
            }}
            if (pillBadge) {{
                pillBadge.textContent = text;
                pillBadge.className = cls;
            }}
        }}

        async function loadDomainSettings() {{
            try {{
                const res = await fetch('/api/settings');
                if (!res.ok) return;
                const data = await res.json();
                const domainInput = document.getElementById('setting-custom-domain');
                const tokenInput = document.getElementById('setting-cf-token');
                const statusEl = document.getElementById('domain-active-status');
                if (domainInput) domainInput.value = data.custom_domain || '';
                if (tokenInput) tokenInput.value = data.cloudflare_tunnel_token || '';
                const reqTokChk = document.getElementById('setting-require-token');
                if (reqTokChk) reqTokChk.checked = (String(data.require_stream_token || '0') === '1');
                const allowedInp = document.getElementById('setting-allowed-domains');
                if (allowedInp) allowedInp.value = data.allowed_embed_domains || '';
                const tgTokInp = document.getElementById('setting-tg-token');
                if (tgTokInp) tgTokInp.value = data.telegram_bot_token || '';
                const tgChatInp = document.getElementById('setting-tg-chat');
                if (tgChatInp) tgChatInp.value = data.telegram_chat_id || '';
                const whInp = document.getElementById('setting-webhook-url');
                if (whInp) whInp.value = data.alert_webhook_url || '';

                updateCloudflareBadges(data.cloudflare_status);

                customDomain = data.custom_domain || '';
                const bannerUrlEl = document.getElementById('banner-server-url');
                if (bannerUrlEl) bannerUrlEl.textContent = getBaseUrl();
                if (statusEl) {{
                    if (data.custom_domain) {{
                        statusEl.textContent = `مربوط بالنطاق: ${{data.custom_domain}}`;
                        statusEl.className = 'text-cyan-400 font-bold';
                    }} else {{
                        statusEl.textContent = `يعمل تلقائياً على عنوان السيرفر (${{window.location.host}})`;
                        statusEl.className = 'text-emerald-400 font-mono';
                    }}
                }}
            }} catch(e) {{
                console.error("Error loading settings:", e);
            }}
        }}

        async function saveDomainSettings(e) {{
            e.preventDefault();
            const inputDomain = document.getElementById('setting-custom-domain').value.trim();
            const cfToken = document.getElementById('setting-cf-token').value.trim();
            try {{
                const res = await fetch('/api/settings', {{
                    method: 'POST',
                    headers: {{ 'Content-Type': 'application/json' }},
                    body: JSON.stringify({{
                        custom_domain: inputDomain,
                        cloudflare_tunnel_token: cfToken
                    }})
                }});
                if (res.ok) {{
                    customDomain = inputDomain;
                    const bannerUrlEl = document.getElementById('banner-server-url');
                    if (bannerUrlEl) bannerUrlEl.textContent = getBaseUrl();
                    showToast("✓ تم حفظ إعدادات الدومين بنجاح!");
                    loadDomainSettings();
                }} else {{
                    showToast("خطأ أثناء حفظ الإعدادات", true);
                }}
            }} catch(e) {{
                showToast("خطأ في الاتصال بالسيرفر", true);
            }}
        }}

        async function saveSecurityAndAlertSettings(e) {{
            if (e) e.preventDefault();
            const payload = {{
                require_stream_token: document.getElementById('setting-require-token')?.checked ? '1' : '0',
                allowed_embed_domains: (document.getElementById('setting-allowed-domains')?.value || '').trim(),
                telegram_bot_token: (document.getElementById('setting-tg-token')?.value || '').trim(),
                telegram_chat_id: (document.getElementById('setting-tg-chat')?.value || '').trim(),
                alert_webhook_url: (document.getElementById('setting-webhook-url')?.value || '').trim()
            }};
            try {{
                const res = await fetch('/api/settings', {{
                    method: 'POST',
                    headers: {{ 'Content-Type': 'application/json' }},
                    body: JSON.stringify(payload)
                }});
                const d = await res.json().catch(() => ({{}}));
                if (res.ok) {{
                    showToast("✓ تم حفظ إعدادات الحماية والتنبيهات!");
                    loadDomainSettings();
                }} else {{
                    showToast(d.detail || "فشل حفظ الإعدادات", true);
                }}
            }} catch(err) {{
                showToast("خطأ في الاتصال بالسيرفر", true);
            }}
        }}

        async function testAlertSettings() {{
            try {{
                const res = await fetch('/api/settings/test-alert', {{ method: 'POST' }});
                const d = await res.json().catch(() => ({{}}));
                if (res.ok) {{
                    showToast(d.message || "✓ تم إرسال التنبيه التجريبي!");
                }} else {{
                    showToast(d.detail || "فشل إرسال التنبيه", true);
                }}
            }} catch(err) {{
                showToast("خطأ في الاتصال بالسيرفر", true);
            }}
        }}

        async function restartCloudflareTunnel() {{
            try {{
                showToast("جاري إعادة تشغيل نفق Cloudflare...");
                const res = await fetch('/api/settings/cloudflare/restart', {{ method: 'POST' }});
                const d = await res.json().catch(() => ({{}}));
                if (res.ok) {{
                    updateCloudflareBadges(d.cloudflare_status);
                    showToast("✓ تمت إعادة تشغيل نفق Cloudflare!");
                }} else {{
                    showToast(d.detail || "فشل إعادة تشغيل النفق", true);
                }}
            }} catch(err) {{
                showToast("خطأ في الاتصال بالسيرفر", true);
            }}
        }}

        function downloadBackup() {{
            window.location.href = '/api/backup/export';
        }}

        async function restoreBackupFile(inputEl) {{
            const file = inputEl.files && inputEl.files[0];
            if (!file) return;
            if (!confirm("استعادة النسخة الاحتياطية ستستبدل القنوات والمستخدمين والإعدادات الحالية. هل تريد المتابعة؟")) {{
                inputEl.value = '';
                return;
            }}
            try {{
                const text = await file.text();
                const res = await fetch('/api/backup/restore', {{
                    method: 'POST',
                    headers: {{ 'Content-Type': 'application/json' }},
                    body: text
                }});
                const d = await res.json().catch(() => ({{}}));
                if (res.ok) {{
                    showToast(d.message || "✓ تمت استعادة النسخة الاحتياطية بنجاح!");
                    loadChannels();
                    loadUsers();
                    loadDomainSettings();
                }} else {{
                    showToast(d.detail || "فشلت الاستعادة", true);
                }}
            }} catch(err) {{
                showToast("ملف JSON غير صالح: " + err.message, true);
            }} finally {{
                inputEl.value = '';
            }}
        }}

        async function clearCustomDomain() {{
            document.getElementById('setting-custom-domain').value = '';
            try {{
                const res = await fetch('/api/settings', {{
                    method: 'POST',
                    headers: {{ 'Content-Type': 'application/json' }},
                    body: JSON.stringify({{
                        custom_domain: ''
                    }})
                }});
                if (res.ok) {{
                    customDomain = '';
                    const bannerUrlEl = document.getElementById('banner-server-url');
                    if (bannerUrlEl) bannerUrlEl.textContent = getBaseUrl();
                    showToast("✓ تم إلغاء ربط الدومين بنجاح. اللوحة تعتمد الآن على عنوان السيرفر مباشرة!");
                    loadDomainSettings();
                }}
            }} catch(e) {{
                showToast("خطأ في الاتصال بالسيرفر", true);
            }}
        }}

        async function logout() {{
            await fetch('/api/logout', {{ method: 'POST' }});
            window.location.href = '/login';
        }}

        function closeModal(modalId) {{
            const m = document.getElementById(modalId);
            m.classList.add('hidden');
            m.classList.remove('flex');
        }}

        const hostHeaderEl = document.getElementById('header-server-host');
        if (hostHeaderEl) hostHeaderEl.textContent = window.location.host;
        const bannerUrlEl = document.getElementById('banner-server-url');
        if (bannerUrlEl) bannerUrlEl.textContent = getBaseUrl();


        // ==============================================================================
        // XTREAM PROXY DASHBOARD CONTROLLERS & UTILITIES
        // ==============================================================================
        function setXpLoading(show, title, msg) {{
            const box = document.getElementById('xp-loading-box');
            const tEl = document.getElementById('xp-loading-title');
            const mEl = document.getElementById('xp-loading-msg');
            if (!box) return;
            if (show) {{
                if (title && tEl) tEl.textContent = title;
                if (msg && mEl) mEl.textContent = msg;
                box.classList.remove('hidden');
            }} else {{
                box.classList.add('hidden');
            }}
        }}

        async function loadXtreamProxyConfig() {{
            try {{
                const res = await fetch('/api/xtream/proxy/config');
                if (!res.ok) return;
                const d = await res.json();
                
                const setVal = (id, val) => {{
                    const el = document.getElementById(id);
                    if (el) el.value = val || '';
                }};
                const setTxt = (id, val) => {{
                    const el = document.getElementById(id);
                    if (el) el.textContent = val || '';
                }};

                const toggle = document.getElementById('xtream-proxy-enable-toggle');
                if (toggle) toggle.checked = Boolean(d.enabled);

                setVal('xp-host', d.upstream_host);
                setVal('xp-user', d.upstream_user);
                setVal('xp-pass', d.upstream_pass);
                setVal('xp-ua', d.upstream_ua || 'VLC/3.0.18 LibVLC/3.0.18');
                setVal('xp-client-user', d.client_user || 'user1');
                setVal('xp-client-pass', d.client_pass || '123456');
                setVal('xp-client-max-conns', String(d.client_max_connections !== undefined ? d.client_max_connections : 0));
                setVal('xp-client-exp-date', d.client_exp_date || '');

                const relayChk = document.getElementById('xp-shared-relay');
                if (relayChk) relayChk.checked = (d.shared_relay !== false);
                const bufSel = document.getElementById('xp-buffer-kb');
                if (bufSel) bufSel.value = String(d.buffer_kb || 512);

                const maxC = Number(d.client_max_connections || 0);
                const activeC = Number(d.active_connections || 0);
                const expTxt = d.client_exp_date ? ` | الانتهاء: ${{d.client_exp_date}}` : '';
                setTxt('xp-active-conns-badge', `المتصلون الآن: ${{activeC}} / ${{maxC > 0 ? maxC : '∞'}}${{expTxt}}`);
                setTxt('xp-relay-status-badge', `قنوات موزّعة الآن: ${{Number(d.active_relays || 0)}}`);

                const baseUrl = d.base_url || getBaseUrl();
                let port = '443';
                try {{
                    const u = new URL(baseUrl);
                    port = u.port || (u.protocol === 'https:' ? '443' : '80');
                }} catch(e) {{}}

                const displayUser = d.client_user || 'user1';
                const displayPass = d.client_pass || '123456';

                setTxt('xp-display-host', baseUrl);
                setTxt('xp-display-port', port);
                setTxt('xp-display-user', displayUser);
                setTxt('xp-display-pass', displayPass);

                const cUser = encodeURIComponent(displayUser);
                const cPass = encodeURIComponent(displayPass);
                const m3uUrl = baseUrl + '/get.php?username=' + cUser + '&password=' + cPass + '&type=m3u_plus';
                const apiUrl = baseUrl + '/player_api.php?username=' + cUser + '&password=' + cPass;

                setVal('xp-display-m3u', m3uUrl);
                setVal('xp-display-api', apiUrl);
            }} catch(e) {{
                console.error("loadXtreamProxyConfig error:", e);
            }}
        }}

        async function saveXtreamProxyConfig() {{
            const btn = document.getElementById('btn-xp-save');
            const origText = btn ? btn.innerHTML : '';
            if (btn) {{
                btn.disabled = true;
                btn.innerHTML = '<span class="inline-block animate-spin me-1">🌀</span> جاري الحفظ...';
            }}
            setXpLoading(true, "جاري حفظ الإعدادات...", "يتم حفظ بيانات السيرفر والمشتركين وتحديث الروابط وكاش الخادم...");

            const host = (document.getElementById('xp-host')?.value || '').trim();
            const user = (document.getElementById('xp-user')?.value || '').trim();
            const pass = (document.getElementById('xp-pass')?.value || '').trim();
            const ua = (document.getElementById('xp-ua')?.value || '').trim();
            const clientUser = (document.getElementById('xp-client-user')?.value || 'user1').trim() || 'user1';
            const clientPass = (document.getElementById('xp-client-pass')?.value || '123456').trim() || '123456';
            const clientMaxConns = parseInt(document.getElementById('xp-client-max-conns')?.value || '0') || 0;
            const clientExpDate = (document.getElementById('xp-client-exp-date')?.value || '').trim();
            const sharedRelay = document.getElementById('xp-shared-relay')?.checked ?? true;
            const bufferKb = parseInt(document.getElementById('xp-buffer-kb')?.value || '512') || 512;
            const enabled = document.getElementById('xtream-proxy-enable-toggle')?.checked ?? true;

            try {{
                const res = await fetch('/api/xtream/proxy/config', {{
                    method: 'POST',
                    headers: {{ 'Content-Type': 'application/json' }},
                    body: JSON.stringify({{
                        enabled: enabled,
                        upstream_host: host,
                        upstream_user: user,
                        upstream_pass: pass,
                        upstream_ua: ua,
                        client_user: clientUser,
                        client_pass: clientPass,
                        client_max_connections: clientMaxConns,
                        client_exp_date: clientExpDate,
                        shared_relay: sharedRelay,
                        buffer_kb: bufferKb
                    }})
                }});
                const rawText = await res.text();
                let d = {{}};
                try {{ d = JSON.parse(rawText); }} catch (_) {{}}
                if (res.ok) {{
                    showToast("✓ تم حفظ إعدادات الإكستريم وتحديث بيانات المشتركين بنجاح!");
                    await loadXtreamProxyConfig();
                }} else {{
                    showToast(d.detail || ("فشل حفظ الإعدادات (HTTP " + res.status + ")"), true);
                }}
            }} catch(e) {{
                showToast("خطأ أثناء الحفظ: " + e.message, true);
            }} finally {{
                setXpLoading(false);
                if (btn) {{
                    btn.disabled = false;
                    btn.innerHTML = origText;
                }}
            }}
        }}

        async function testXtreamProxyConnection() {{
            const btn = document.getElementById('btn-xp-test');
            const resBox = document.getElementById('xp-test-result');
            const origText = btn ? btn.innerHTML : '';
            if (btn) {{
                btn.disabled = true;
                btn.innerHTML = '<span class="inline-block animate-spin me-1">🌀</span> جاري فحص الاتصال...';
            }}
            if (resBox) resBox.classList.add('hidden');
            setXpLoading(true, "جاري فحص الاتصال بالمزود...", "يتم التحقق من صحة الحساب واستجابة السيرفر الأصلي...");

            const host = (document.getElementById('xp-host')?.value || '').trim();
            const user = (document.getElementById('xp-user')?.value || '').trim();
            const pass = (document.getElementById('xp-pass')?.value || '').trim();
            const ua = (document.getElementById('xp-ua')?.value || '').trim();

            try {{
                const res = await fetch('/api/xtream/proxy/test', {{
                    method: 'POST',
                    headers: {{ 'Content-Type': 'application/json' }},
                    body: JSON.stringify({{
                        upstream_host: host,
                        upstream_user: user,
                        upstream_pass: pass,
                        upstream_ua: ua
                    }})
                }});
                const d = await res.json();
                if (resBox) {{
                    resBox.classList.remove('hidden');
                    if (res.ok && d.success) {{
                        resBox.className = "p-3.5 rounded-xl text-xs bg-emerald-950/40 border border-emerald-500/40 text-emerald-300 space-y-1.5";
                        resBox.innerHTML = '<div class="flex items-center gap-2 font-bold text-emerald-400"><span>✓ تم الاتصال بنجاح</span><span class="px-2 py-0.5 rounded-full bg-emerald-500/20 text-[10px] font-mono">' + escapeHtml(d.status || 'Active') + '</span></div><div class="grid grid-cols-2 gap-2 text-[11px] text-slate-300 pt-1"><div>عدد الباقات المتاحة: <strong class="text-white">' + escapeHtml(String(d.categories_count || 0)) + '</strong></div><div>الاتصالات القصوى: <strong class="text-white">' + escapeHtml(String(d.max_connections || '1')) + '</strong></div></div>';
                        showToast("✓ تم تأكيد الاتصال بسيرفر المزود بنجاح!");
                    }} else {{
                        resBox.className = "p-3 rounded-xl text-xs bg-red-950/40 border border-red-500/40 text-red-300";
                        resBox.textContent = '❌ ' + (d.detail || 'فشل الاتصال بسيرفر المزود');
                        showToast(d.detail || "فشل الاتصال بالمزود", true);
                    }}
                }}
            }} catch(e) {{
                if (resBox) {{
                    resBox.classList.remove('hidden');
                    resBox.className = "p-3 rounded-xl text-xs bg-red-950/40 border border-red-500/40 text-red-300";
                    resBox.textContent = '❌ خطأ في الاتصال: ' + e.message;
                }}
                showToast("خطأ في الاتصال: " + e.message, true);
            }} finally {{
                setXpLoading(false);
                if (btn) {{
                    btn.disabled = false;
                    btn.innerHTML = origText;
                }}
            }}
        }}

        async function warmXtreamCache() {{
            const btn = document.getElementById('btn-xp-warm');
            const origText = btn ? btn.innerHTML : '';
            if (btn) {{
                btn.disabled = true;
                btn.innerHTML = '<span class="inline-block animate-spin me-1">⚡</span> جاري جلب وتخزين القنوات والأفلام...';
            }}
            setXpLoading(true, "جاري التخزين المسبق فائق السرعة...", "يتم جلب كافة القنوات الحية، باقات VOD (الأفلام)، والمسلسلات في الذاكرة المؤقتة لتشغيل فوري وبدون أي تأخير...");

            try {{
                const res = await fetch('/api/xtream/proxy/warm_cache', {{
                    method: 'POST',
                    headers: {{ 'Content-Type': 'application/json' }},
                    body: JSON.stringify({{}})
                }});
                const d = await res.json();
                if (res.ok && d.success) {{
                    showToast('✓ تم بنجاح: تم تخزين ' + d.live_count + ' قناة + ' + d.vod_count + ' فيلم + ' + d.series_count + ' مسلسل في الذاكرة لتشغيل فوري!');
                }} else {{
                    showToast(d.detail || "تعذر إكمال التخزين المسبق", true);
                }}
            }} catch(e) {{
                showToast("خطأ أثناء التخزين المسبق: " + e.message, true);
            }} finally {{
                setXpLoading(false);
                if (btn) {{
                    btn.disabled = false;
                    btn.innerHTML = origText;
                }}
            }}
        }}

        function refreshXtreamProxyCache() {{
            warmXtreamCache();
        }}

        function copyText(elementId) {{
            const el = document.getElementById(elementId);
            if (!el) return;
            const text = el.textContent || el.innerText || '';
            navigator.clipboard.writeText(text.trim()).then(() => {{
                showToast("✓ تم النسخ إلى الحافظة!");
            }}).catch(() => {{
                const ta = document.createElement('textarea');
                ta.value = text.trim();
                document.body.appendChild(ta);
                ta.select();
                document.execCommand('copy');
                document.body.removeChild(ta);
                showToast("✓ تم النسخ إلى الحافظة!");
            }});
        }}

        function copyInputText(elementId) {{
            const el = document.getElementById(elementId);
            if (!el) return;
            el.select();
            navigator.clipboard.writeText(el.value).then(() => {{
                showToast("✓ تم نسخ الرابط بنجاح!");
            }}).catch(() => {{
                document.execCommand('copy');
                showToast("✓ تم نسخ الرابط بنجاح!");
            }});
        }}

        function _escHtml(s) {{
            return String(s ?? '').replace(/[&<>"']/g, c => ({{'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}}[c]));
        }}

        function _fmtUptime(sec) {{
            const s = Math.max(0, Number(sec || 0));
            const h = Math.floor(s / 3600);
            const m = Math.floor((s % 3600) / 60);
            const r = s % 60;
            return h > 0 ? `${{h}}س ${{m}}د` : `${{m}}د ${{r}}ث`;
        }}

        async function loadMonitorOverview() {{
            try {{
                const res = await fetch('/api/monitor/overview');
                if (!res.ok) return;
                const data = await res.json();
                document.getElementById('monitor-summary').textContent = `${{data.total_viewers || 0}} مشاهد • ${{data.unique_ips || 0}} IP`;

                const sessBody = document.getElementById('monitor-sessions-body');
                if (!data.sessions || data.sessions.length === 0) {{
                    sessBody.innerHTML = '<tr><td colspan="5" class="py-4 text-center text-slate-500">لا يوجد مشاهدون متصلون حالياً</td></tr>';
                }} else {{
                    sessBody.innerHTML = data.sessions.map(s => `
                        <tr class="hover:bg-slate-800/40">
                            <td class="py-2 px-2 font-semibold text-white">${{_escHtml(s.username)}}</td>
                            <td class="py-2 px-2 font-mono text-slate-300">${{_escHtml(s.ip)}}</td>
                            <td class="py-2 px-2 text-sky-300">${{_escHtml(s.slug)}}</td>
                            <td class="py-2 px-2">${{s.streams}}</td>
                            <td class="py-2 px-2">
                                <button onclick="kickViewerSession(${{JSON.stringify(s.username)}}, ${{JSON.stringify(s.ip)}})" class="px-2 py-1 rounded-lg bg-rose-600/20 hover:bg-rose-600/40 text-rose-300 text-[11px]">فصل</button>
                            </td>
                        </tr>
                    `).join('');
                }}

                const relBody = document.getElementById('monitor-relays-body');
                if (!data.relays || data.relays.length === 0) {{
                    relBody.innerHTML = '<tr><td colspan="4" class="py-4 text-center text-slate-500">لا توجد موزعات نشطة حالياً</td></tr>';
                }} else {{
                    relBody.innerHTML = data.relays.map(r => `
                        <tr class="hover:bg-slate-800/40">
                            <td class="py-2 px-2 font-mono text-amber-300">${{_escHtml(r.stream_spec)}}</td>
                            <td class="py-2 px-2">${{r.subscribers}}</td>
                            <td class="py-2 px-2">${{r.buffer_kb}} KB</td>
                            <td class="py-2 px-2">
                                <button onclick="stopRelay(${{JSON.stringify(r.key)}})" class="px-2 py-1 rounded-lg bg-rose-600/20 hover:bg-rose-600/40 text-rose-300 text-[11px]">إيقاف</button>
                            </td>
                        </tr>
                    `).join('');
                }}

                const ffBody = document.getElementById('monitor-ffmpeg-body');
                if (!data.ffmpeg_streams || data.ffmpeg_streams.length === 0) {{
                    ffBody.innerHTML = '<tr><td colspan="6" class="py-4 text-center text-slate-500">لا توجد قنوات محلية قيد البث حالياً</td></tr>';
                }} else {{
                    ffBody.innerHTML = data.ffmpeg_streams.map(f => `
                        <tr class="hover:bg-slate-800/40">
                            <td class="py-2 px-2 font-semibold text-white">${{_escHtml(f.name)}} <span class="text-slate-500 font-mono">(${{_escHtml(f.slug)}})</span></td>
                            <td class="py-2 px-2 font-mono text-slate-300">${{f.pid}}</td>
                            <td class="py-2 px-2 text-emerald-300">${{_fmtUptime(f.uptime_sec)}}</td>
                            <td class="py-2 px-2">${{f.using_fallback ? '<span class="text-amber-400">احتياطي</span>' : '<span class="text-emerald-400">أساسي</span>'}}</td>
                            <td class="py-2 px-2">${{f.viewers}}</td>
                            <td class="py-2 px-2">
                                <button onclick="restartChannelFromMonitor(${{f.channel_id}})" class="px-2 py-1 rounded-lg bg-sky-600/20 hover:bg-sky-600/40 text-sky-300 text-[11px]">إعادة تشغيل</button>
                            </td>
                        </tr>
                    `).join('');
                }}
            }} catch (e) {{
                console.error("loadMonitorOverview error:", e);
            }}
        }}

        async function kickViewerSession(username, ip) {{
            try {{
                const res = await fetch('/api/monitor/kick', {{
                    method: 'POST',
                    headers: {{ 'Content-Type': 'application/json' }},
                    body: JSON.stringify({{ username, ip }})
                }});
                if (res.ok) {{
                    showToast("✓ تم فصل الجلسة");
                    loadMonitorOverview();
                }}
            }} catch (e) {{}}
        }}

        async function stopRelay(key) {{
            try {{
                const res = await fetch('/api/monitor/relay/stop', {{
                    method: 'POST',
                    headers: {{ 'Content-Type': 'application/json' }},
                    body: JSON.stringify({{ key }})
                }});
                if (res.ok) {{
                    showToast("✓ تم إيقاف الموزع المشترك");
                    loadMonitorOverview();
                }}
            }} catch (e) {{}}
        }}

        async function restartChannelFromMonitor(id) {{
            try {{
                const res = await fetch(`/api/channels/${{id}}/restart`, {{ method: 'POST' }});
                if (res.ok) {{
                    showToast("✓ جاري إعادة تشغيل البث...");
                    setTimeout(loadMonitorOverview, 1200);
                }}
            }} catch (e) {{}}
        }}

        async function loadAuditLogs() {{
            try {{
                const lvl = document.getElementById('logs-level-filter')?.value || '';
                const q = document.getElementById('logs-search-input')?.value || '';
                const res = await fetch(`/api/logs/audit?level=${{encodeURIComponent(lvl)}}&q=${{encodeURIComponent(q)}}`);
                if (!res.ok) return;
                const data = await res.json();

                const blkBox = document.getElementById('logs-blocked-list');
                if (!data.blocked || data.blocked.length === 0) {{
                    blkBox.innerHTML = '<span class="text-slate-500">لا توجد عناوين مقيدة حالياً</span>';
                }} else {{
                    blkBox.innerHTML = data.blocked.map(b => `
                        <span class="inline-flex items-center gap-2 px-2.5 py-1 rounded-lg bg-rose-950/60 border border-rose-700/40 text-rose-200 font-mono">
                            ${{_escHtml(b.key)}} (${{b.attempts}})
                            <button onclick="unblockRateKey(${{JSON.stringify(b.key)}})" class="text-emerald-400 hover:text-emerald-300 underline">رفع</button>
                        </span>
                    `).join('');
                }}

                const body = document.getElementById('logs-audit-body');
                if (!data.logs || data.logs.length === 0) {{
                    body.innerHTML = '<tr><td colspan="4" class="py-4 text-center text-slate-500">لا توجد سجلات مطابقة</td></tr>';
                }} else {{
                    body.innerHTML = data.logs.map(l => {{
                        const lvlCls = l.level === 'ERROR' ? 'text-rose-400' : (l.level === 'WARNING' ? 'text-amber-400' : 'text-emerald-400');
                        return `
                            <tr class="hover:bg-slate-900/60">
                                <td class="py-2 px-3 text-slate-500 whitespace-nowrap">${{_escHtml(l.timestamp || '')}}</td>
                                <td class="py-2 px-3 font-bold ${{lvlCls}}">${{_escHtml(l.level || '')}}</td>
                                <td class="py-2 px-3 text-sky-300">${{_escHtml(l.slug || '-')}}</td>
                                <td class="py-2 px-3 text-slate-200">${{_escHtml(l.message || '')}}</td>
                            </tr>
                        `;
                    }}).join('');
                }}
            }} catch (e) {{
                console.error("loadAuditLogs error:", e);
            }}
        }}

        async function unblockRateKey(key) {{
            try {{
                const res = await fetch('/api/logs/unblock', {{
                    method: 'POST',
                    headers: {{ 'Content-Type': 'application/json' }},
                    body: JSON.stringify({{ key }})
                }});
                if (res.ok) {{
                    showToast("✓ تم رفع التقييد");
                    loadAuditLogs();
                }}
            }} catch (e) {{}}
        }}

        function _fmtP2PBytes(bytes) {{
            const b = Number(bytes || 0);
            if (b >= 1073741824) return (b / 1073741824).toFixed(2) + ' GB';
            if (b >= 1048576) return (b / 1048576).toFixed(2) + ' MB';
            if (b >= 1024) return (b / 1024).toFixed(1) + ' KB';
            return b + ' B';
        }}

        async function loadP2PDistribution() {{
            try {{
                const period = document.getElementById('p2p-period-filter')?.value || '24h';
                const slug = document.getElementById('p2p-channel-filter')?.value || '';
                const quality = document.getElementById('p2p-quality-filter')?.value.trim() || '';
                const qs = new URLSearchParams({{ period, slug, quality }}).toString();
                const res = await fetch('/api/p2p/stats?' + qs);
                if (!res.ok) return;
                const d = await res.json();

                const s = d.settings || {{}};
                const badge = document.getElementById('p2p-status-badge');
                if (badge) {{
                    if (s.p2p_enabled) {{
                        badge.textContent = 'مفعّل';
                        badge.className = 'text-[11px] px-2.5 py-0.5 rounded-full bg-emerald-500/15 text-emerald-400 border border-emerald-500/30';
                    }} else {{
                        badge.textContent = 'متوقف';
                        badge.className = 'text-[11px] px-2.5 py-0.5 rounded-full bg-rose-500/15 text-rose-400 border border-rose-500/30';
                    }}
                }}

                setChk('p2p-cfg-enabled', Boolean(s.p2p_enabled));
                setVal('p2p-cfg-priority', s.p2p_priority_percent ?? 85);
                setVal('p2p-cfg-timeout', s.p2p_peer_timeout_ms ?? 3500);
                setVal('p2p-cfg-max-peers', s.p2p_max_peers ?? 20);
                setVal('p2p-cfg-cache-mb', s.p2p_cache_mb ?? 100);
                setVal('p2p-cfg-cache-ttl', s.p2p_cache_ttl_sec ?? 120);
                setVal('p2p-cfg-rollout', s.p2p_rollout_percent ?? 100);
                setVal('p2p-cfg-stun', s.p2p_stun_servers || '');
                setVal('p2p-cfg-trackers', s.p2p_trackers || '');
                setVal('p2p-cfg-turn-url', s.p2p_turn_url || '');
                setVal('p2p-cfg-turn-user', s.p2p_turn_user || '');
                setVal('p2p-cfg-turn-pass', s.p2p_turn_pass || '');

                const t = d.totals || {{}};
                const setTxt = (id, txt) => {{ const el = document.getElementById(id); if (el) el.textContent = txt; }};
                setTxt('p2p-kpi-peers', String(t.connected_peers ?? 0));
                setTxt('p2p-kpi-p2p-bytes', _fmtP2PBytes(t.p2p_bytes || 0));
                setTxt('p2p-kpi-http-bytes', _fmtP2PBytes(t.vps_http_bytes || 0));
                setTxt('p2p-kpi-saved', (t.saved_percent !== null && t.saved_percent !== undefined) ? (t.saved_percent + '%') : 'غير متاح');
                setTxt('p2p-kpi-fallbacks', String(t.http_fallbacks ?? 0));
                setTxt('p2p-kpi-errors', String((t.p2p_errors || 0) + (t.segment_errors || 0)));

                const chSel = document.getElementById('p2p-channel-filter');
                if (chSel && Array.isArray(d.channels)) {{
                    const cur = chSel.value;
                    chSel.innerHTML = '<option value="">كل القنوات</option>' + d.channels.map(c => `<option value="${{_escHtml(c.slug)}}">${{_escHtml(c.name)}} (/${{_escHtml(c.slug)}})</option>`).join('');
                    chSel.value = cur;
                }}

                const chBody = document.getElementById('p2p-channels-body');
                if (chBody && Array.isArray(d.channels)) {{
                    if (!d.channels.length) {{
                        chBody.innerHTML = '<tr><td colspan="3" class="py-4 text-center text-slate-500">لا توجد قنوات</td></tr>';
                    }} else {{
                        chBody.innerHTML = d.channels.map(c => {{
                            const on = Boolean(c.p2p_enabled);
                            const p2pUrl = `/p2p/player/${{encodeURIComponent(c.slug)}}`;
                            return `
                                <tr class="hover:bg-slate-900/60">
                                    <td class="py-2 px-2">
                                        <div class="font-semibold text-white">${{_escHtml(c.name)}}</div>
                                        <div class="text-[10px] text-slate-400 font-mono">/${{_escHtml(c.slug)}}</div>
                                    </td>
                                    <td class="py-2 px-2">
                                        <button onclick="toggleChannelP2P(${{c.id}}, ${{on ? 0 : 1}})" class="px-2.5 py-1 rounded-lg text-[11px] font-bold ${{on ? 'bg-emerald-500/20 text-emerald-300 border border-emerald-500/30' : 'bg-slate-800 text-slate-400 border border-slate-700'}}">
                                            ${{on ? 'مفعّل' : 'متوقف'}}
                                        </button>
                                    </td>
                                    <td class="py-2 px-2">
                                        <a href="${{p2pUrl}}" target="_blank" class="px-2.5 py-1 rounded-lg bg-cyan-600/20 hover:bg-cyan-600/30 text-cyan-300 border border-cyan-500/30 text-[11px] font-semibold inline-block">▶ فتح مشغّل P2P</a>
                                    </td>
                                </tr>
                            `;
                        }}).join('');
                    }}
                }}

                const bdBody = document.getElementById('p2p-breakdown-body');
                if (bdBody) {{
                    const rows = d.breakdown || [];
                    if (!rows.length) {{
                        bdBody.innerHTML = '<tr><td colspan="6" class="py-4 text-center text-slate-500">لا توجد حركة بث مسجلة في هذه الفترة</td></tr>';
                    }} else {{
                        bdBody.innerHTML = rows.map(r => `
                            <tr class="hover:bg-slate-900/60">
                                <td class="py-2 px-2 text-sky-300">${{_escHtml(r.slug)}}</td>
                                <td class="py-2 px-2 text-slate-300">${{_escHtml(r.quality)}}</td>
                                <td class="py-2 px-2 text-cyan-400">${{r.peers}}</td>
                                <td class="py-2 px-2 text-emerald-400">${{_fmtP2PBytes(r.p2p_bytes)}}</td>
                                <td class="py-2 px-2 text-amber-400">${{_fmtP2PBytes(r.vps_http_bytes)}}</td>
                                <td class="py-2 px-2 text-brand-500">${{(r.saved_percent !== null && r.saved_percent !== undefined) ? (r.saved_percent + '%') : 'غير متاح'}}</td>
                            </tr>
                        `).join('');
                    }}
                }}
            }} catch (e) {{
                console.error("loadP2PDistribution error:", e);
            }}
        }}

        async function saveP2PSettings() {{
            try {{
                const payload = {{
                    p2p_enabled: document.getElementById('p2p-cfg-enabled')?.checked ? 1 : 0,
                    p2p_priority_percent: parseInt(document.getElementById('p2p-cfg-priority')?.value || '85'),
                    p2p_peer_timeout_ms: parseInt(document.getElementById('p2p-cfg-timeout')?.value || '3500'),
                    p2p_max_peers: parseInt(document.getElementById('p2p-cfg-max-peers')?.value || '20'),
                    p2p_cache_mb: parseInt(document.getElementById('p2p-cfg-cache-mb')?.value || '100'),
                    p2p_cache_ttl_sec: parseInt(document.getElementById('p2p-cfg-cache-ttl')?.value || '120'),
                    p2p_rollout_percent: parseInt(document.getElementById('p2p-cfg-rollout')?.value || '100'),
                    p2p_stun_servers: (document.getElementById('p2p-cfg-stun')?.value || '').trim(),
                    p2p_trackers: (document.getElementById('p2p-cfg-trackers')?.value || '').trim(),
                    p2p_turn_url: (document.getElementById('p2p-cfg-turn-url')?.value || '').trim(),
                    p2p_turn_user: (document.getElementById('p2p-cfg-turn-user')?.value || '').trim(),
                    p2p_turn_pass: (document.getElementById('p2p-cfg-turn-pass')?.value || '').trim(),
                }};
                const res = await fetch('/api/p2p/settings', {{
                    method: 'POST',
                    headers: {{ 'Content-Type': 'application/json' }},
                    body: JSON.stringify(payload)
                }});
                if (res.ok) {{
                    showToast('✓ تم حفظ إعدادات P2P بنجاح');
                    loadP2PDistribution();
                }} else {{
                    showToast('فشل حفظ إعدادات P2P', true);
                }}
            }} catch (e) {{
                showToast('خطأ في الاتصال: ' + e.message, true);
            }}
        }}

        async function toggleChannelP2P(cid, enabled) {{
            try {{
                const res = await fetch(`/api/p2p/channels/${{cid}}/toggle`, {{
                    method: 'POST',
                    headers: {{ 'Content-Type': 'application/json' }},
                    body: JSON.stringify({{ p2p_enabled: enabled }})
                }});
                if (res.ok) {{
                    showToast(enabled ? '✓ تم تفعيل P2P للقناة' : '✓ تم إيقاف P2P للقناة');
                    loadChannels();
                    loadP2PDistribution();
                }}
            }} catch (e) {{}}
        }}

        applyLanguage(currentLang);
        loadChannels();
        loadSchedulerEvents();
        loadDomainSettings();
        loadXtreamProxyConfig();
        fetchSystemMetrics();
        setInterval(fetchSystemMetrics, 4000);
        setInterval(loadChannels, 5000);
        setInterval(loadSchedulerEvents, 10000);
        setInterval(() => {{
            const monPanel = document.getElementById('panel-monitor');
            if (monPanel && !monPanel.classList.contains('hidden')) loadMonitorOverview();
            const p2pPanel = document.getElementById('panel-p2p');
            if (p2pPanel && !p2pPanel.classList.contains('hidden')) loadP2PDistribution();
        }}, 5000);
    </script>
</body>
</html>
"""

# ==============================================================================
# 10. LOGIN PAGE TEMPLATE
# ==============================================================================

HTML_LOGIN = """<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>تسجيل الدخول | IPTV Rebroadcast Panel</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800&display=swap');
        body { font-family: 'Cairo', sans-serif; }
    </style>
</head>
<body class="bg-slate-950 text-slate-100 min-h-screen flex items-center justify-center p-4">
    <div class="max-w-md w-full bg-slate-900/80 backdrop-blur-xl border border-slate-800 rounded-3xl p-8 shadow-2xl space-y-6">
        <div class="text-center space-y-2">
            <div class="w-14 h-14 mx-auto rounded-2xl bg-gradient-to-tr from-green-600 to-blue-500 flex items-center justify-center shadow-lg shadow-green-600/20">
                <svg class="w-8 h-8 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 10l4.553-2.276A1 1 0 0121 8.618v6.764a1 1 0 01-1.447.894L15 14M5 18h8a2 2 0 002-2V8a2 2 0 00-2-2H5a2 2 0 00-2 2v8a2 2 0 002 2z"/></svg>
            </div>
            <h2 class="text-2xl font-black text-white tracking-tight">IPTV REBROADCAST PANEL</h2>
            <p class="text-xs text-slate-400">لوحة التحكم السحابية لإعادة بث القنوات التلفزيونية</p>
            <div class="pt-1">
                <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full text-[11px] font-mono bg-emerald-500/10 text-emerald-400 border border-emerald-500/20">
                    <span class="w-1.5 h-1.5 rounded-full bg-emerald-400 animate-ping"></span>
                    <span id="login-host">ONLINE</span>
                </span>
            </div>
        </div>

        <form id="login-form" onsubmit="handleLogin(event)" class="space-y-4">
            <div id="error-box" class="hidden p-3 rounded-xl bg-red-600/20 border border-red-500/30 text-red-400 text-xs font-semibold text-center"></div>
            <div>
                <label class="block text-xs font-semibold text-slate-400 mb-1">اسم المستخدم</label>
                <input type="text" id="username" required autocomplete="username" class="w-full bg-slate-950 border border-slate-800 rounded-xl px-4 py-2.5 text-sm text-white focus:outline-none focus:border-green-500">
            </div>
            <div>
                <label class="block text-xs font-semibold text-slate-400 mb-1">كلمة المرور</label>
                <input type="password" id="password" required autocomplete="current-password" class="w-full bg-slate-950 border border-slate-800 rounded-xl px-4 py-2.5 text-sm text-white focus:outline-none focus:border-green-500">
            </div>
            <button type="submit" class="w-full py-3 px-4 rounded-xl bg-green-600 hover:bg-green-500 text-white font-bold text-sm shadow-lg shadow-green-600/20 transition">
                تسجيل الدخول
            </button>
        </form>

        <div class="text-center pt-2 border-t border-slate-800/80">
            <p class="text-[11px] text-slate-500">IPTV Panel Standalone Cloud Edition</p>
        </div>
    </div>

    <script>
        async function handleLogin(e) {
            e.preventDefault();
            const errBox = document.getElementById('error-box');
            errBox.classList.add('hidden');
            const res = await fetch('/api/login', {
                method: 'POST',
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify({
                    username: document.getElementById('username').value,
                    password: document.getElementById('password').value
                })
            });
            if (res.ok) {
                window.location.href = '/';
            } else {
                const data = await res.json();
                errBox.textContent = data.detail || "اسم المستخدم أو كلمة المرور غير صحيحة";
                errBox.classList.remove('hidden');
            }
        }
        if (document.getElementById('login-host')) {
            document.getElementById('login-host').textContent = window.location.host || 'ONLINE';
        }
    </script>
</body>
</html>
"""

# ==============================================================================
# 11. HTTP ENDPOINTS & ROUTING
# ==============================================================================

async def parse_json_body(request: Request) -> Optional[dict]:
    try:
        data = await request.json()
        return data if isinstance(data, dict) else None
    except Exception:
        return None

async def page_dashboard(request: Request):
    user = get_current_user(request)
    if not user or user.get("role") != "admin":
        return RedirectResponse("/login")
    return HTMLResponse(HTML_DASHBOARD)

async def page_login(request: Request):
    user = get_current_user(request)
    if user and user.get("role") == "admin":
        return RedirectResponse("/")
    return HTMLResponse(HTML_LOGIN)

async def api_login(request: Request):
    client_ip = get_client_ip(request)
    rate_key = f"login:{client_ip}"
    if RateLimiter.is_blocked(rate_key, max_attempts=8, window=60):
        return JSONResponse({"detail": "تم حظر تسجيل الدخول مؤقتاً لكثرة المحاولات الخاطئة، انتظر دقيقة"}, status_code=429)

    body = await parse_json_body(request)
    if body is None:
        return JSONResponse({"detail": "Invalid JSON"}, status_code=400)

    username = str(body.get("username", "")).strip()
    password = str(body.get("password", ""))

    user = JsonDB.get_user_by_username(username)
    if not user or not JsonDB.is_user_subscription_valid(user) or not verify_password(password, user["password_hash"], user["salt"]):
        RateLimiter.record_failure(rate_key, window=60)
        return JSONResponse({"detail": "اسم المستخدم أو كلمة المرور غير صحيحة أو الحساب منتهي الصلاحية"}, status_code=401)

    RateLimiter.reset(rate_key)
    token = create_session_token(user["username"], user["role"], user["password_hash"])
    is_https = (request.url.scheme == "https" or request.headers.get("x-forwarded-proto", "").lower() == "https")
    response = JSONResponse({"status": "success", "username": user["username"], "role": user["role"]})
    response.set_cookie(
        "iptv_session",
        token,
        max_age=86400 * 7,
        httponly=True,
        samesite="lax",
        secure=is_https,
        path="/"
    )
    return response

async def api_logout(request: Request):
    resp = JSONResponse({"status": "logged_out"})
    resp.delete_cookie("iptv_session", path="/")
    return resp

async def api_metrics(request: Request):
    user = get_current_user(request)
    if not user or user.get("role") != "admin":
        return JSONResponse({"detail": "Unauthorized"}, status_code=401)
    metrics = SystemMonitor.get_metrics()
    metrics["total_viewers"] = ViewerTracker.get_total_viewers()
    metrics["unique_viewers"] = ViewerTracker.get_unique_ips_count()
    return JSONResponse(metrics)

async def api_list_channels(request: Request):
    user = get_current_user(request)
    if not user or user.get("role") != "admin":
        return JSONResponse({"detail": "Unauthorized"}, status_code=401)

    rows = JsonDB.get_channels()
    rows.sort(key=lambda x: x.get("id", 0), reverse=True)
    is_admin = (user.get("role") == "admin")
    channels = []
    for c in rows:
        ch_dict = dict(c)
        if not is_admin:
            for secret_key in ("source_url", "fallback_source_url", "rtmp_push_url", "drm_clearkey", "output_drm_key", "output_drm_secret", "http_cookie", "http_referer", "http_origin"):
                if ch_dict.get(secret_key):
                    ch_dict[secret_key] = "🔒 PROTECTED"
            ch_dict["custom_headers"] = []
        slug = ch_dict.get("slug", "")
        ch_dict["viewers"] = ViewerTracker.get_channel_viewers(slug)
        ch_dict["total_views"] = ViewerTracker.get_channel_total_views(slug)
        channels.append(ch_dict)
    return JSONResponse(channels)

_VALID_SOURCE_FORMATS = ("auto", "hls", "mpegts", "dash", "flv", "mp4", "rtsp", "rtmp")
_VALID_QUALITY_POLICIES = ("highest", "1080", "720", "480", "lowest", "first")

def _normalize_channel_drm_fields(body: dict, existing: Optional[dict] = None) -> dict:
    prev = existing or {}
    src_fmt = str(body.get("source_format", prev.get("source_format", "auto")) or "auto").strip().lower()
    if src_fmt not in _VALID_SOURCE_FORMATS:
        src_fmt = "auto"
    q_policy = str(body.get("source_quality_policy", prev.get("source_quality_policy", "highest")) or "highest").strip().lower()
    if q_policy not in _VALID_QUALITY_POLICIES:
        q_policy = "highest"
    raw_enabled = body.get("output_drm_enabled", prev.get("output_drm_enabled", 0))
    out_enabled = 1 if str(raw_enabled).strip().lower() in ("1", "true", "yes", "on") else 0
    raw_key = str(body.get("output_drm_key", prev.get("output_drm_key", "")) or "").strip()
    clean_key = re.sub(r"[^a-fA-F0-9]", "", raw_key)[:32]
    if out_enabled and len(clean_key) != 32:
        clean_key = secrets.token_hex(16)
    return {
        "source_format": src_fmt,
        "source_quality_policy": q_policy,
        "output_drm_enabled": out_enabled,
        "output_drm_key": clean_key,
        "output_drm_secret": str(body.get("output_drm_secret", prev.get("output_drm_secret", "")) or "").strip()[:120],
        "output_required_ua": sanitize_http_header_value(body.get("output_required_ua", prev.get("output_required_ua", "")))[:200],
        "output_required_referer": sanitize_http_header_value(body.get("output_required_referer", prev.get("output_required_referer", "")))[:200],
    }

def _extract_custom_headers(raw_headers) -> list:
    if not isinstance(raw_headers, list):
        return []
    result = []
    for h in raw_headers:
        if isinstance(h, dict):
            k = sanitize_http_header_value(h.get("key", "")).replace(":", "")
            v = sanitize_http_header_value(h.get("value", ""))
            if k:
                result.append({"key": k, "value": v})
    return result

def _opt_int(val):
    try:
        return int(val) if val not in (None, "", "null") else None
    except Exception:
        return None

async def api_probe_channel_source(request: Request):
    """Inspect source stream URL via FFprobe/HLS parser and return available qualities."""
    user = get_current_user(request)
    if not user or user.get("role") != "admin":
        return JSONResponse({"detail": "Unauthorized"}, status_code=401)

    body = await parse_json_body(request)
    if body is None:
        return JSONResponse({"detail": "Invalid JSON"}, status_code=400)

    source_url = str(body.get("source_url", "")).strip()
    if not source_url or not is_safe_stream_source_url(source_url):
        return JSONResponse({"success": False, "detail": "رابط المصدر غير صالح أو غير مدعوم"}, status_code=400)

    src_fmt = str(body.get("source_format", "auto") or "auto").strip().lower()
    if src_fmt not in _VALID_SOURCE_FORMATS:
        src_fmt = "auto"
    q_policy = str(body.get("source_quality_policy", "highest") or "highest").strip().lower()
    if q_policy not in _VALID_QUALITY_POLICIES:
        q_policy = "highest"
    drm_ck = StreamSupervisor._normalize_clearkey(body.get("drm_clearkey", ""))
    ua = sanitize_http_header_value(body.get("http_user_agent", "")) or "VLC/3.0.18 LibVLC/3.0.18"
    ref = sanitize_http_header_value(body.get("http_referer", ""))
    orig = sanitize_http_header_value(body.get("http_origin", ""))
    ck = sanitize_http_header_value(body.get("http_cookie", ""))
    custom_h = _extract_custom_headers(body.get("custom_headers"))

    h_list = [f"User-Agent: {ua}", "Accept: */*"]
    h_dict = {"User-Agent": ua, "Accept": "*/*"}
    if ref:
        h_list.append(f"Referer: {ref}")
        h_dict["Referer"] = ref
    if orig:
        h_list.append(f"Origin: {orig}")
        h_dict["Origin"] = orig
    if ck:
        h_list.append(f"Cookie: {ck}")
        h_dict["Cookie"] = ck
    for h in custom_h:
        if h.get("key") and h.get("value"):
            h_list.append(f"{h['key']}: {h['value']}")
            h_dict[h["key"]] = h["value"]
    hdrs_str = "\r\n".join(h_list) + "\r\n"

    def _run_probe():
        hls_res = StreamSupervisor._resolve_http_hls_variant(source_url, h_dict, source_format=src_fmt, policy=q_policy)
        eff_url = hls_res.get("url") or source_url
        probe_res = StreamSupervisor.probe_source_stream(
            eff_url,
            source_format=src_fmt,
            drm_clearkey=drm_ck,
            user_agent=ua,
            referer=ref,
            headers_str=hdrs_str,
            policy=q_policy,
            detected_hls=bool(hls_res.get("is_hls")),
            force_refresh=True,
        )
        return hls_res, probe_res

    hls_res, probe_res = await asyncio.to_thread(_run_probe)
    variants = hls_res.get("variants") or []
    streams = probe_res.get("video_streams") or []
    if not streams and not variants:
        return JSONResponse({"success": False, "detail": "تعذر قراءة مسارات الفيديو من الرابط — تأكد من الرابط أو الترويسات (User-Agent / Referer)"}, status_code=400)

    all_qualities = variants if len(variants) > len(streams) else streams
    selected_w = probe_res.get("src_w") or hls_res.get("width") or None
    selected_h = probe_res.get("src_h") or hls_res.get("height") or None
    return JSONResponse({
        "success": True,
        "selected_width": selected_w,
        "selected_height": selected_h,
        "selected_bitrate": probe_res.get("src_bitrate") or hls_res.get("bandwidth") or None,
        "has_audio": probe_res.get("has_audio", True),
        "variants": [
            {
                "width": q.get("width", 0),
                "height": q.get("height", 0),
                "bandwidth": q.get("bandwidth") or q.get("bitrate") or 0,
                "codec": q.get("codec", ""),
            }
            for q in all_qualities
        ],
    })

async def api_create_channel(request: Request):
    user = get_current_user(request)
    if not user or user.get("role") != "admin":
        return JSONResponse({"detail": "Unauthorized"}, status_code=401)

    body = await parse_json_body(request)
    if body is None:
        return JSONResponse({"detail": "Invalid JSON"}, status_code=400)

    name = str(body.get("name", "")).strip()
    slug = StreamSupervisor.clean_slug(str(body.get("slug", "")).strip())
    source_url = str(body.get("source_url", "")).strip()
    transcode_mode = str(body.get("transcode_mode", "copy")).strip().lower()
    audio_codec = str(body.get("audio_codec", "aac")).strip().lower()
    if audio_codec not in AUDIO_CODECS:
        audio_codec = "aac"
    auto_restart = int(body.get("auto_restart", 1))
    logo_url = str(body.get("logo_url", "")).strip()
    logo_mode = str(body.get("logo_mode", "none")).strip()
    rtmp_push_url = str(body.get("rtmp_push_url", "")).strip()
    fallback_source_url = str(body.get("fallback_source_url", "")).strip()
    overlay_text = str(body.get("overlay_text", "")).strip()
    text_position = str(body.get("text_position", "top_right")).strip()
    text_color = str(body.get("text_color", "white")).strip()
    try:
        text_size = int(body.get("text_size", 26))
    except Exception:
        text_size = 26

    if not name or not slug or not source_url:
        return JSONResponse({"detail": "جميع الحقول المطلوبة يجب ملؤها"}, status_code=400)
    if not is_safe_stream_source_url(source_url):
        return JSONResponse({"detail": "رابط المصدر غير صالح أو غير مدعوم"}, status_code=400)
    if fallback_source_url and not is_safe_stream_source_url(fallback_source_url):
        return JSONResponse({"detail": "رابط المصدر الاحتياطي غير صالح"}, status_code=400)
    if rtmp_push_url and not is_safe_stream_source_url(rtmp_push_url):
        return JSONResponse({"detail": "رابط RTMP غير صالح"}, status_code=400)

    try:
        cid = JsonDB.create_channel({
            "name": name,
            "slug": slug,
            "source_url": source_url,
            "transcode_mode": transcode_mode,
            "audio_codec": audio_codec,
            "auto_restart": auto_restart,
            "logo_url": logo_url,
            "logo_mode": logo_mode,
            "rtmp_push_url": rtmp_push_url,
            "overlay_text": overlay_text,
            "text_position": text_position,
            "text_color": text_color,
            "text_size": text_size,
            "multi_profiles": body.get("multi_profiles", ["720p", "480p", "360p"]),
            "text_shadow": int(body.get("text_shadow", 0)),
            "shadow_color": body.get("shadow_color", "black@0.8"),
            "shadow_x": int(body.get("shadow_x", 3)),
            "shadow_y": int(body.get("shadow_y", 3)),
            "enable_blur": int(body.get("enable_blur", 0)),
            "blur_x": int(body.get("blur_x", 0)),
            "blur_y": int(body.get("blur_y", 0)),
            "blur_w": int(body.get("blur_w", 120)),
            "blur_h": int(body.get("blur_h", 60)),
            "blur_power": int(body.get("blur_power", 10)),
            "enable_delogo": int(body.get("enable_delogo", 0)),
            "delogo_x": int(body.get("delogo_x", 0)),
            "delogo_y": int(body.get("delogo_y", 0)),
            "delogo_w": int(body.get("delogo_w", 120)),
            "delogo_h": int(body.get("delogo_h", 60)),
            "color_enhancement": body.get("color_enhancement", "none"),
            "voice_effect": body.get("voice_effect", "none"),
            "ticker_enabled": int(body.get("ticker_enabled", 0)),
            "ticker_text": body.get("ticker_text", ""),
            "ticker_speed": int(body.get("ticker_speed", 120)),
            "ticker_direction": body.get("ticker_direction", "rtl"),
            "ticker_position": body.get("ticker_position", "bottom"),
            "ticker_fontsize": int(body.get("ticker_fontsize", 24)),
            "ticker_fontcolor": body.get("ticker_fontcolor", "yellow"),
            "ticker_boxcolor": body.get("ticker_boxcolor", "black@0.75"),
            "ultra_buffer": int(body.get("ultra_buffer", 0)),
            "buffer_duration": int(body.get("buffer_duration", 30)),
            "drm_clearkey": str(body.get("drm_clearkey", "")).strip(),
            "http_user_agent": str(body.get("http_user_agent", "")).strip() or "VLC/3.0.18 LibVLC/3.0.18",
            "http_referer": str(body.get("http_referer", "")).strip(),
            "http_origin": str(body.get("http_origin", "")).strip(),
            "http_cookie": str(body.get("http_cookie", "")).strip(),
            "custom_headers": _extract_custom_headers(body.get("custom_headers")),
            "fallback_source_url": fallback_source_url,
            "custom_width": _opt_int(body.get("custom_width")),
            "custom_height": _opt_int(body.get("custom_height")),
            "aspect_ratio_mode": str(body.get("aspect_ratio_mode", "pad")).strip(),
            "logo_x": _opt_int(body.get("logo_x")),
            "logo_y": _opt_int(body.get("logo_y")),
            "logo_w": _opt_int(body.get("logo_w")),
            "logo_h": _opt_int(body.get("logo_h")),
            "category": str(body.get("category", "عام") or "عام").strip()[:60],
            "epg_id": str(body.get("epg_id", "")).strip()[:80],
            "sort_order": _opt_int(body.get("sort_order")) or 0,
            "p2p_enabled": int(body.get("p2p_enabled", 1) if body.get("p2p_enabled") is not None else 1),
            "p2p_priority_percent": _opt_int(body.get("p2p_priority_percent")),
            "p2p_peer_timeout_ms": _opt_int(body.get("p2p_peer_timeout_ms")),
            "p2p_max_peers": _opt_int(body.get("p2p_max_peers")),
            "p2p_cache_mb": _opt_int(body.get("p2p_cache_mb")),
            "p2p_rollout_percent": _opt_int(body.get("p2p_rollout_percent")),
            **_normalize_channel_drm_fields(body),
        })
        return JSONResponse({"status": "created", "id": cid})
    except ValueError:
        return JSONResponse({"detail": "معرف البث (Slug) مستخدم بالفعل"}, status_code=400)

async def api_update_channel(request: Request):
    user = get_current_user(request)
    if not user or user.get("role") != "admin":
        return JSONResponse({"detail": "Unauthorized"}, status_code=401)

    cid = int(request.path_params["id"])
    ch_before = JsonDB.get_channel(cid)
    if not ch_before:
        return JSONResponse({"detail": "القناة غير موجودة"}, status_code=404)

    body = await parse_json_body(request)
    if body is None:
        return JSONResponse({"detail": "Invalid JSON"}, status_code=400)

    was_running = bool(ch_before.get("status") in ("online", "running"))

    name = str(body.get("name", ch_before.get("name", ""))).strip()
    slug = StreamSupervisor.clean_slug(str(body.get("slug", ch_before.get("slug", ""))).strip())
    source_url = str(body.get("source_url", ch_before.get("source_url", ""))).strip()
    transcode_mode = str(body.get("transcode_mode", ch_before.get("transcode_mode", "copy"))).strip().lower()
    audio_codec = str(body.get("audio_codec", ch_before.get("audio_codec", "aac"))).strip().lower()
    if audio_codec not in AUDIO_CODECS:
        audio_codec = "aac"
    fallback_source_url = str(body.get("fallback_source_url", ch_before.get("fallback_source_url", ""))).strip()
    rtmp_push_url = str(body.get("rtmp_push_url", ch_before.get("rtmp_push_url", ""))).strip()

    if not name or not slug or not source_url:
        return JSONResponse({"detail": "الاسم والمعرف ورابط المصدر مطلوبة"}, status_code=400)
    if not is_safe_stream_source_url(source_url):
        return JSONResponse({"detail": "رابط المصدر غير صالح أو غير مدعوم"}, status_code=400)
    if fallback_source_url and not is_safe_stream_source_url(fallback_source_url):
        return JSONResponse({"detail": "رابط المصدر الاحتياطي غير صالح"}, status_code=400)
    if rtmp_push_url and not is_safe_stream_source_url(rtmp_push_url):
        return JSONResponse({"detail": "رابط RTMP غير صالح"}, status_code=400)

    try:
        text_size = int(body.get("text_size", ch_before.get("text_size", 26)))
    except Exception:
        text_size = 26

    updates = {
        "name": name,
        "slug": slug,
        "source_url": source_url,
        "transcode_mode": transcode_mode,
        "audio_codec": audio_codec,
        "auto_restart": int(body.get("auto_restart", ch_before.get("auto_restart", 1))),
        "logo_url": str(body.get("logo_url", ch_before.get("logo_url", ""))).strip(),
        "logo_mode": str(body.get("logo_mode", ch_before.get("logo_mode", "none"))).strip(),
        "rtmp_push_url": rtmp_push_url,
        "overlay_text": str(body.get("overlay_text", ch_before.get("overlay_text", ""))).strip(),
        "text_position": str(body.get("text_position", ch_before.get("text_position", "top_right"))).strip(),
        "text_color": str(body.get("text_color", ch_before.get("text_color", "white"))).strip(),
        "text_size": text_size,
        "multi_profiles": body.get("multi_profiles", ch_before.get("multi_profiles", ["720p", "480p", "360p"])),
        "text_shadow": int(body.get("text_shadow", ch_before.get("text_shadow", 0))),
        "shadow_color": body.get("shadow_color", ch_before.get("shadow_color", "black@0.8")),
        "shadow_x": int(body.get("shadow_x", ch_before.get("shadow_x", 3))),
        "shadow_y": int(body.get("shadow_y", ch_before.get("shadow_y", 3))),
        "enable_blur": int(body.get("enable_blur", ch_before.get("enable_blur", 0))),
        "blur_x": int(body.get("blur_x", ch_before.get("blur_x", 0))),
        "blur_y": int(body.get("blur_y", ch_before.get("blur_y", 0))),
        "blur_w": int(body.get("blur_w", ch_before.get("blur_w", 120))),
        "blur_h": int(body.get("blur_h", ch_before.get("blur_h", 60))),
        "blur_power": int(body.get("blur_power", ch_before.get("blur_power", 10))),
        "enable_delogo": int(body.get("enable_delogo", ch_before.get("enable_delogo", 0))),
        "delogo_x": int(body.get("delogo_x", ch_before.get("delogo_x", 0))),
        "delogo_y": int(body.get("delogo_y", ch_before.get("delogo_y", 0))),
        "delogo_w": int(body.get("delogo_w", ch_before.get("delogo_w", 120))),
        "delogo_h": int(body.get("delogo_h", ch_before.get("delogo_h", 60))),
        "color_enhancement": body.get("color_enhancement", ch_before.get("color_enhancement", "none")),
        "voice_effect": body.get("voice_effect", ch_before.get("voice_effect", "none")),
        "ticker_enabled": int(body.get("ticker_enabled", ch_before.get("ticker_enabled", 0))),
        "ticker_text": body.get("ticker_text", ch_before.get("ticker_text", "")),
        "ticker_speed": int(body.get("ticker_speed", ch_before.get("ticker_speed", 120))),
        "ticker_direction": body.get("ticker_direction", ch_before.get("ticker_direction", "rtl")),
        "ticker_position": body.get("ticker_position", ch_before.get("ticker_position", "bottom")),
        "ticker_fontsize": int(body.get("ticker_fontsize", ch_before.get("ticker_fontsize", 24))),
        "ticker_fontcolor": body.get("ticker_fontcolor", ch_before.get("ticker_fontcolor", "yellow")),
        "ticker_boxcolor": body.get("ticker_boxcolor", ch_before.get("ticker_boxcolor", "black@0.75")),
        "ultra_buffer": int(body.get("ultra_buffer", ch_before.get("ultra_buffer", 0))),
        "buffer_duration": int(body.get("buffer_duration", ch_before.get("buffer_duration", 30))),
        "drm_clearkey": str(body.get("drm_clearkey", ch_before.get("drm_clearkey", ""))).strip(),
        "http_user_agent": str(body.get("http_user_agent", ch_before.get("http_user_agent", ""))).strip(),
        "http_referer": str(body.get("http_referer", ch_before.get("http_referer", ""))).strip(),
        "http_origin": str(body.get("http_origin", ch_before.get("http_origin", ""))).strip(),
        "http_cookie": str(body.get("http_cookie", ch_before.get("http_cookie", ""))).strip(),
        "custom_headers": _extract_custom_headers(body["custom_headers"]) if "custom_headers" in body else ch_before.get("custom_headers", []),
        "fallback_source_url": fallback_source_url,
        "custom_width": _opt_int(body["custom_width"]) if "custom_width" in body else ch_before.get("custom_width"),
        "custom_height": _opt_int(body["custom_height"]) if "custom_height" in body else ch_before.get("custom_height"),
        "aspect_ratio_mode": str(body.get("aspect_ratio_mode", ch_before.get("aspect_ratio_mode", "pad"))).strip(),
        "logo_x": _opt_int(body["logo_x"]) if "logo_x" in body else ch_before.get("logo_x"),
        "logo_y": _opt_int(body["logo_y"]) if "logo_y" in body else ch_before.get("logo_y"),
        "logo_w": _opt_int(body["logo_w"]) if "logo_w" in body else ch_before.get("logo_w"),
        "logo_h": _opt_int(body["logo_h"]) if "logo_h" in body else ch_before.get("logo_h"),
        "category": str(body.get("category", ch_before.get("category", "عام")) or "عام").strip()[:60],
        "epg_id": str(body.get("epg_id", ch_before.get("epg_id", ""))).strip()[:80],
        "sort_order": _opt_int(body["sort_order"]) if "sort_order" in body and body["sort_order"] is not None else int(ch_before.get("sort_order", 0) or 0),
        "p2p_enabled": int(body["p2p_enabled"]) if "p2p_enabled" in body and body["p2p_enabled"] is not None else int(ch_before.get("p2p_enabled", 1) if ch_before.get("p2p_enabled") is not None else 1),
        "p2p_priority_percent": _opt_int(body["p2p_priority_percent"]) if "p2p_priority_percent" in body else ch_before.get("p2p_priority_percent"),
        "p2p_peer_timeout_ms": _opt_int(body["p2p_peer_timeout_ms"]) if "p2p_peer_timeout_ms" in body else ch_before.get("p2p_peer_timeout_ms"),
        "p2p_max_peers": _opt_int(body["p2p_max_peers"]) if "p2p_max_peers" in body else ch_before.get("p2p_max_peers"),
        "p2p_cache_mb": _opt_int(body["p2p_cache_mb"]) if "p2p_cache_mb" in body else ch_before.get("p2p_cache_mb"),
        "p2p_rollout_percent": _opt_int(body["p2p_rollout_percent"]) if "p2p_rollout_percent" in body else ch_before.get("p2p_rollout_percent"),
        **_normalize_channel_drm_fields(body, ch_before),
    }

    if was_running:
        await asyncio.to_thread(StreamSupervisor.stop_stream, cid)

    try:
        JsonDB.update_channel(cid, updates)
    except ValueError:
        return JSONResponse({"detail": "معرف البث (Slug) مستخدم بالفعل لقناة أخرى"}, status_code=400)

    if was_running:
        await asyncio.sleep(0.3)
        await asyncio.to_thread(StreamSupervisor.start_stream, cid)

    return JSONResponse({"status": "updated"})

async def api_upload_logo(request: Request):
    user = get_current_user(request)
    if not user or user.get("role") != "admin":
        return JSONResponse({"detail": "Unauthorized"}, status_code=401)

    try:
        form = await request.form()
        file_obj = form.get("file")
        if not file_obj:
            return JSONResponse({"detail": "لم يتم اختيار أي ملف"}, status_code=400)

        orig_filename = getattr(file_obj, "filename", "logo.png")
        ext = os.path.splitext(orig_filename)[1].lower()
        if ext not in [".png", ".jpg", ".jpeg", ".webp", ".gif", ".mp4", ".webm", ".mov"]:
            ext = ".png"

        safe_name = f"uploaded_logo_{secrets.token_hex(4)}{ext}"
        save_path = os.path.join(LOGOS_DIR, safe_name)

        contents = await file_obj.read()
        if len(contents) < 10:
            return JSONResponse({"detail": "الملف المرفوع فارغ"}, status_code=400)
        if len(contents) > 20 * 1024 * 1024:
            return JSONResponse({"detail": "حجم الملف يتجاوز الحد الأقصى (20MB)"}, status_code=400)

        with open(save_path, "wb") as f:
            f.write(contents)

        return JSONResponse({
            "status": "success",
            "filename": safe_name,
            "path": save_path
        })
    except Exception as e:
        return JSONResponse({"detail": f"فشل رفع الملف: {str(e)}"}, status_code=500)

async def api_test_logo(request: Request):
    user = get_current_user(request)
    if not user or user.get("role") != "admin":
        return JSONResponse({"detail": "Unauthorized"}, status_code=401)

    body = await parse_json_body(request)
    if body is None:
        return JSONResponse({"detail": "Invalid JSON"}, status_code=400)

    url = str(body.get("url", "")).strip()
    if not url:
        return JSONResponse({"detail": "الرابط فارغ"}, status_code=400)

    path = await asyncio.to_thread(StreamSupervisor.prepare_logo, "preview_test", url)
    if path and os.path.isfile(path) and os.path.getsize(path) > 50:
        return JSONResponse({"status": "success", "path": path})
    else:
        return JSONResponse({"detail": "تعذر تحميل الشعار من الرابط. يمكنك استخدام زر 'رفع صورة من جهازك'."}, status_code=400)


from collections import deque


def _align_mpegts_burst(chunks: List[bytes]) -> bytes:
    """Concatenate cached chunks and align start to an MPEG-TS 0x47 sync boundary."""
    if not chunks:
        return b""
    raw = b"".join(chunks)
    if len(raw) >= 376:
        limit = min(512, len(raw) - 189)
        for i in range(limit):
            if raw[i] == 0x47 and raw[i + 188] == 0x47:
                return raw[i:] if i > 0 else raw
    return raw


class _LiveUpstreamRelay:
    """Single-upstream, multi-viewer MPEG-TS relay hub with aligned burst ring buffer & auto-reconnect."""
    def __init__(self, key: str, candidate_urls: List[str], headers: Dict[str, str], buffer_bytes: int = 1536 * 1024):
        self.key = key
        self.candidate_urls = candidate_urls
        self.headers = headers
        self.max_buffer_bytes = max(64 * 1024, min(8 * 1024 * 1024, int(buffer_bytes or 1536 * 1024)))
        self.ring: deque = deque()
        self.ring_bytes = 0
        self.subscribers: set = set()
        self.stop_event = asyncio.Event()
        self._pump_task: Optional[asyncio.Task] = None
        self._grace_task: Optional[asyncio.Task] = None

    async def subscribe(self):
        if self._grace_task and not self._grace_task.done():
            self._grace_task.cancel()
            self._grace_task = None
        q: asyncio.Queue = asyncio.Queue(maxsize=256)
        burst = _align_mpegts_burst(list(self.ring))
        self.subscribers.add(q)
        if self._pump_task is None or self._pump_task.done():
            self.stop_event.clear()
            self._pump_task = asyncio.create_task(self._pump())
        return q, burst

    def unsubscribe(self, q: asyncio.Queue):
        self.subscribers.discard(q)
        if not self.subscribers and (self._grace_task is None or self._grace_task.done()):
            try:
                self._grace_task = asyncio.create_task(self._grace_shutdown())
            except RuntimeError:
                pass

    async def _grace_shutdown(self):
        try:
            await asyncio.sleep(8.0)
            if not self.subscribers:
                await self.close()
        except asyncio.CancelledError:
            pass

    async def close(self):
        self.stop_event.set()
        if self._grace_task and not self._grace_task.done():
            self._grace_task.cancel()
        if self._pump_task and not self._pump_task.done():
            self._pump_task.cancel()
            try:
                await self._pump_task
            except Exception:
                pass
        for q in list(self.subscribers):
            try:
                q.put_nowait(None)
            except asyncio.QueueFull:
                pass
        self.subscribers.clear()
        self.ring.clear()
        self.ring_bytes = 0
        XtreamProxyManager._relays.pop(self.key, None)

    def _push_chunk(self, chunk: bytes):
        self.ring.append(chunk)
        self.ring_bytes += len(chunk)
        while self.ring_bytes > self.max_buffer_bytes and len(self.ring) > 1:
            old = self.ring.popleft()
            self.ring_bytes -= len(old)

        for q in list(self.subscribers):
            if q.full():
                try:
                    q.get_nowait()
                except asyncio.QueueEmpty:
                    pass
            try:
                q.put_nowait(chunk)
            except asyncio.QueueFull:
                pass

    async def _pump(self):
        attempt = 0
        max_retries = 12
        client = XtreamProxyManager.get_client()
        while not self.stop_event.is_set() and attempt <= max_retries:
            resp = None
            got_data = False
            try:
                for u_idx, url in enumerate(self.candidate_urls):
                    req = client.build_request("GET", url, headers=self.headers)
                    resp = await client.send(req, stream=True)
                    if resp.status_code < 400:
                        break
                    await resp.aclose()
                    resp = None
                    if u_idx == len(self.candidate_urls) - 1:
                        break

                if resp is None:
                    attempt += 1
                    await asyncio.sleep(min(1.5, 0.3 * attempt))
                    continue

                async for chunk in resp.aiter_bytes(chunk_size=65536):
                    if self.stop_event.is_set():
                        break
                    if chunk:
                        got_data = True
                        attempt = 0
                        self._push_chunk(chunk)
                        if not self.subscribers and self._grace_task is None:
                            break

                if self.stop_event.is_set() or (not self.subscribers and self._grace_task is None):
                    break
                attempt = (attempt + 1) if not got_data else 1
                await asyncio.sleep(0.25)
            except asyncio.CancelledError:
                break
            except Exception:
                attempt += 1
                await asyncio.sleep(min(1.5, 0.3 * attempt))
            finally:
                if resp is not None:
                    try:
                        await resp.aclose()
                    except Exception:
                        pass

        # Signal any waiting consumers to terminate cleanly
        for q in list(self.subscribers):
            try:
                q.put_nowait(None)
            except asyncio.QueueFull:
                pass
        XtreamProxyManager._relays.pop(self.key, None)


class XtreamProxyManager:
    """
    Full Xtream Codes Server & Proxy Engine.
    Emulates an authentic Xtream Codes IPTV server under the local domain,
    rewriting all channel, category, movie, and series links.
    Proxies live streams with low latency, shared single-upstream relay fan-out,
    auto-reconnect, and automatic User-Agent spoofing.
    """
    _cache: Dict[str, Any] = {}
    _cache_time: Dict[str, float] = {}
    _cache_ttl: Dict[str, int] = {}
    _lock = threading.Lock()
    _http_client: Optional[httpx.AsyncClient] = None
    _relays: Dict[str, _LiveUpstreamRelay] = {}

    @classmethod
    def get_client(cls) -> httpx.AsyncClient:
        if cls._http_client is None or cls._http_client.is_closed:
            verify_ssl = os.environ.get("XTREAM_INSECURE_SSL", "0").strip() != "1"
            upstream_proxy = os.environ.get("XTREAM_UPSTREAM_PROXY", "").strip() or None
            client_kwargs = {
                "timeout": httpx.Timeout(connect=6.0, read=30.0, write=15.0, pool=10.0),
                "verify": verify_ssl,
                "follow_redirects": True,
                "limits": httpx.Limits(max_connections=400, max_keepalive_connections=120, keepalive_expiry=90.0),
            }
            if upstream_proxy:
                client_kwargs["proxy"] = upstream_proxy
            cls._http_client = httpx.AsyncClient(**client_kwargs)
        return cls._http_client

    @classmethod
    async def stop_all_relays(cls):
        for relay in list(cls._relays.values()):
            try:
                await relay.close()
            except Exception:
                pass
        cls._relays.clear()

    @classmethod
    async def close_client(cls):
        await cls.stop_all_relays()
        if cls._http_client is not None and not cls._http_client.is_closed:
            try:
                await cls._http_client.aclose()
            except Exception:
                pass
            cls._http_client = None

    @classmethod
    def get_cached(cls, key: str, default_ttl: int = 600):
        with cls._lock:
            if key in cls._cache:
                t = cls._cache_time.get(key, 0.0)
                ttl = cls._cache_ttl.get(key, default_ttl)
                if (time.time() - t) < ttl:
                    return cls._cache[key]
                cls._cache.pop(key, None)
                cls._cache_time.pop(key, None)
                cls._cache_ttl.pop(key, None)
        return None

    @classmethod
    def set_cached(cls, key: str, value, ttl: int = 600):
        with cls._lock:
            cls._cache[key] = value
            cls._cache_time[key] = time.time()
            cls._cache_ttl[key] = ttl

    @classmethod
    def clear_cache(cls):
        with cls._lock:
            cls._cache.clear()
            cls._cache_time.clear()
            cls._cache_ttl.clear()

    @classmethod
    def get_config(cls) -> dict:
        try:
            max_conns = max(0, int(JsonDB.get_setting("xtream_client_max_connections", "0") or 0))
        except Exception:
            max_conns = 0
        try:
            buffer_kb = max(64, min(8192, int(JsonDB.get_setting("xtream_buffer_kb", "1536") or 1536)))
        except Exception:
            buffer_kb = 1536
        return {
            "enabled": JsonDB.get_setting("xtream_proxy_enabled", "0") == "1",
            "host": JsonDB.get_setting("xtream_upstream_host", os.environ.get("XTREAM_UPSTREAM_HOST", "")).strip().rstrip("/"),
            "username": JsonDB.get_setting("xtream_upstream_user", os.environ.get("XTREAM_UPSTREAM_USER", "")).strip(),
            "password": JsonDB.get_setting("xtream_upstream_pass", os.environ.get("XTREAM_UPSTREAM_PASS", "")).strip(),
            "user_agent": JsonDB.get_setting("xtream_upstream_ua", "VLC/3.0.18 LibVLC/3.0.18").strip() or "VLC/3.0.18 LibVLC/3.0.18",
            "client_user": JsonDB.get_setting("xtream_client_user", "").strip(),
            "client_pass": JsonDB.get_setting("xtream_client_pass", "").strip(),
            "client_max_connections": max_conns,
            "client_exp_date": JsonDB.get_setting("xtream_client_exp_date", "").strip(),
            "shared_relay": JsonDB.get_setting("xtream_shared_relay", "1") == "1",
            "buffer_kb": buffer_kb,
        }

    @classmethod
    def resolve_user(cls, username: str, password: str) -> Optional[dict]:
        u = (username or "").strip()
        p = (password or "").strip()
        if not u or not p:
            return None

        cfg = cls.get_config()
        # 1. Custom client credentials set in dashboard
        if cfg.get("client_user") and cfg.get("client_pass"):
            if hmac.compare_digest(u, cfg["client_user"]) and hmac.compare_digest(p, cfg["client_pass"]):
                client_rec = {
                    "id": 0,
                    "username": u,
                    "role": "viewer",
                    "status": "active",
                    "exp_date": cfg.get("client_exp_date", ""),
                    "max_connections": cfg.get("client_max_connections", 0),
                }
                if JsonDB.is_user_subscription_valid(client_rec):
                    return client_rec
                return None

        # 2. Panel user accounts (active and not expired)
        users = JsonDB.get_users()
        for user in users:
            if not JsonDB.is_user_subscription_valid(user):
                continue
            if hmac.compare_digest(u, str(user.get("username", ""))):
                h = user.get("password_hash", "")
                s = user.get("salt", "")
                if verify_password(p, h, s):
                    return dict(user)
        return None

    @classmethod
    def authenticate(cls, username: str, password: str) -> bool:
        return cls.resolve_user(username, password) is not None

    @classmethod
    async def query_upstream_api(cls, action: str = "", extra_params: dict = None, force_refresh: bool = False) -> Any:
        cfg = cls.get_config()
        if not cfg["host"] or not cfg["username"] or not cfg["password"]:
            return None
        if not is_safe_remote_http_url(cfg["host"]):
            return None

        extra_key = json.dumps(extra_params or {}, sort_keys=True)
        cache_key = f"api_{action}_{extra_key}"
        if not force_refresh:
            cached = cls.get_cached(cache_key, default_ttl=600)
            if cached is not None:
                return cached

        params = {"username": cfg["username"], "password": cfg["password"]}
        if action:
            params["action"] = action
        if extra_params:
            params.update(extra_params)

        url = f"{cfg['host']}/player_api.php?{urllib.parse.urlencode(params)}"
        headers = {"User-Agent": cfg["user_agent"], "Accept": "*/*", "Accept-Encoding": "identity"}
        try:
            client = cls.get_client()
            r = await client.get(url, headers=headers, timeout=15.0)
            if r.status_code == 200:
                data = r.json()
                cls.set_cached(cache_key, data, ttl=600)
                return data
        except Exception as e:
            print(f"[!] XtreamProxy query_upstream_api error: {e}")
        return None

    @classmethod
    async def get_stream_response(
        cls,
        stream_type: str,
        stream_spec: str,
        username: Optional[str] = None,
        client_ip: Optional[str] = None,
        range_header: Optional[str] = None,
        client_password: str = "",
    ):
        cfg = cls.get_config()
        host = cfg["host"]
        u = cfg["username"]
        p = cfg["password"]
        ua = cfg["user_agent"]

        if not is_safe_remote_http_url(host):
            return Response("Upstream host not configured or invalid", status_code=502)

        safe_spec = stream_spec.lstrip("/")
        if stream_type == "movie":
            upstream_url = f"{host}/movie/{u}/{p}/{safe_spec}"
        elif stream_type == "series":
            upstream_url = f"{host}/series/{u}/{p}/{safe_spec}"
        else:
            upstream_url = f"{host}/live/{u}/{p}/{safe_spec}"

        headers = {
            "User-Agent": ua,
            "Accept": "*/*",
            "Accept-Encoding": "identity",
            "Connection": "keep-alive",
        }
        if range_header:
            headers["Range"] = range_header

        is_m3u8 = safe_spec.lower().endswith(".m3u8")
        content_type = "video/mp2t"
        if is_m3u8:
            content_type = "application/vnd.apple.mpegurl"
        elif safe_spec.lower().endswith(".mp4"):
            content_type = "video/mp4"
        elif safe_spec.lower().endswith(".mkv"):
            content_type = "video/x-matroska"

        resp_headers = {
            "Access-Control-Allow-Origin": "*",
            "Access-Control-Allow-Methods": "GET, HEAD, OPTIONS",
            "Access-Control-Allow-Headers": "*",
            "Cache-Control": "no-cache",
            "X-Accel-Buffering": "no",
            "Connection": "close",
        }

        slot_key = f"xp_{stream_type}_{safe_spec}"

        # High-speed shared live relay for continuous MPEG-TS live streams
        if stream_type == "live" and cfg.get("shared_relay", True) and not is_m3u8:
            dead_keys = [k for k, r in cls._relays.items() if r.stop_event.is_set()]
            for k in dead_keys:
                cls._relays.pop(k, None)
            candidate_urls = [upstream_url, f"{host}/{u}/{p}/{safe_spec}"]
            relay_key = f"{host}|{u}|{safe_spec}"
            relay = cls._relays.get(relay_key)
            if relay is None or relay.stop_event.is_set():
                relay = _LiveUpstreamRelay(
                    relay_key,
                    candidate_urls,
                    headers=headers,
                    buffer_bytes=int(cfg.get("buffer_kb", 512)) * 1024,
                )
                cls._relays[relay_key] = relay

            async def shared_live_generator():
                ViewerTracker.acquire_stream_slot(slot_key, client_ip or "", username=username)
                q, burst = await relay.subscribe()
                last_hb = time.time()
                try:
                    if burst:
                        yield burst
                    while True:
                        chunk = await q.get()
                        if chunk is None:
                            break
                        now = time.time()
                        if client_ip and (now - last_hb) >= 8.0:
                            last_hb = now
                            ViewerTracker.record_activity(slot_key, client_ip, username=username)
                        yield chunk
                finally:
                    relay.unsubscribe(q)
                    ViewerTracker.release_stream_slot(client_ip or "", username=username)

            return StreamingResponse(shared_live_generator(), media_type=content_type, headers=resp_headers)

        if is_m3u8:
            client = cls.get_client()
            resp = None
            try:
                req = client.build_request("GET", upstream_url, headers=headers)
                resp = await client.send(req, follow_redirects=True)
                if resp.status_code >= 400 and stream_type == "live":
                    alt_url = f"{host}/{u}/{p}/{safe_spec}"
                    alt_req = client.build_request("GET", alt_url, headers=headers)
                    alt_resp = await client.send(alt_req, follow_redirects=True)
                    if alt_resp.status_code < 400:
                        await resp.aclose()
                        resp = alt_resp
                    else:
                        await alt_resp.aclose()
                if resp.status_code >= 400:
                    return Response(f"Upstream M3U8 error ({resp.status_code})", status_code=502)
                raw_text = resp.text
                final_url = str(resp.url)
            except Exception as e:
                return Response(f"Upstream M3U8 fetch failed: {e}", status_code=502)
            finally:
                if resp is not None:
                    try:
                        await resp.aclose()
                    except Exception:
                        pass
            if client_ip:
                ViewerTracker.record_activity(slot_key, client_ip, username=username)
            rewritten = _rewrite_upstream_m3u8(raw_text, final_url, username or "", client_password)
            return Response(rewritten, status_code=200, media_type="application/vnd.apple.mpegurl", headers=resp_headers)

        # Direct low-latency stream (with VOD Range seeking & Live auto-reconnect)
        async def direct_stream_generator():
            ViewerTracker.acquire_stream_slot(slot_key, client_ip or "", username=username)
            client = cls.get_client()
            max_tries = 3 if (stream_type == "live" and not is_m3u8) else 1
            last_hb = time.time()
            try:
                for attempt in range(max_tries):
                    resp = None
                    try:
                        req = client.build_request("GET", upstream_url, headers=headers)
                        resp = await client.send(req, stream=True)
                        if resp.status_code >= 400 and stream_type == "live":
                            alt_url = f"{host}/{u}/{p}/{safe_spec}"
                            alt_req = client.build_request("GET", alt_url, headers=headers)
                            alt_resp = await client.send(alt_req, stream=True)
                            if alt_resp.status_code < 400:
                                await resp.aclose()
                                resp = alt_resp
                            else:
                                await alt_resp.aclose()

                        if resp.status_code < 400:
                            async for chunk in resp.aiter_bytes(chunk_size=65536):
                                if chunk:
                                    now = time.time()
                                    if client_ip and (now - last_hb) >= 8.0:
                                        last_hb = now
                                        ViewerTracker.record_activity(slot_key, client_ip, username=username)
                                    yield chunk
                        if attempt >= max_tries - 1:
                            break
                        await asyncio.sleep(0.25)
                    except Exception:
                        if attempt >= max_tries - 1:
                            break
                        await asyncio.sleep(0.25)
                    finally:
                        if resp is not None:
                            try:
                                await resp.aclose()
                            except Exception:
                                pass
            finally:
                ViewerTracker.release_stream_slot(client_ip or "", username=username)

        return StreamingResponse(
            direct_stream_generator(),
            media_type=content_type,
            headers=resp_headers
        )

def _sign_xtream_hls_url(username: str, target_url: str) -> str:
    msg = f"{username}\n{target_url}".encode("utf-8")
    return hmac.new(get_secret_key().encode("utf-8"), msg, hashlib.sha256).hexdigest()[:32]

def _verify_xtream_hls_url(username: str, target_url: str, sig: str) -> bool:
    if not sig or not target_url:
        return False
    expected = _sign_xtream_hls_url(username, target_url)
    return hmac.compare_digest(expected, sig)

def _rewrite_upstream_m3u8(raw_text: str, base_url: str, username: str, client_password: str) -> str:
    u_enc = urllib.parse.quote(username or "", safe="")
    p_enc = urllib.parse.quote(client_password or "", safe="")

    def _wrap(raw_uri: str) -> str:
        abs_url = urllib.parse.urljoin(base_url, raw_uri.strip())
        if not is_safe_remote_http_url(abs_url):
            return raw_uri
        sig = _sign_xtream_hls_url(username or "", abs_url)
        return f"/xtream/hls/{u_enc}/{p_enc}?u={urllib.parse.quote(abs_url, safe='')}&sig={sig}"

    out_lines = []
    for line in (raw_text or "").splitlines():
        stripped = line.strip()
        if not stripped:
            out_lines.append(line)
            continue
        if stripped.startswith("#"):
            if 'URI="' in line:
                line = re.sub(r'URI="([^"]+)"', lambda m: f'URI="{_wrap(m.group(1))}"', line)
            out_lines.append(line)
            continue
        out_lines.append(_wrap(stripped))
    return "\n".join(out_lines) + "\n"

def parse_xtream_info(url: str = "", host: str = "", username: str = "", password: str = ""):
    u = url.strip()
    h = host.strip()
    usr = username.strip()
    pwd = password.strip()

    if u:
        try:
            parsed = urllib.parse.urlparse(u)
            qs = urllib.parse.parse_qs(parsed.query)
            if "username" in qs and "password" in qs:
                h = f"{parsed.scheme}://{parsed.netloc}"
                usr = qs["username"][0]
                pwd = qs["password"][0]
            else:
                m = re.search(r"/live/([^/]+)/([^/]+)/", parsed.path)
                if m:
                    h = f"{parsed.scheme}://{parsed.netloc}"
                    usr = m.group(1)
                    pwd = m.group(2)
        except Exception:
            pass
    if h.endswith("/"):
        h = h[:-1]
    return h, usr, pwd

async def api_xtream_categories(request: Request):
    user = get_current_user(request)
    if not user or user.get("role") != "admin":
        return JSONResponse({"detail": "Unauthorized"}, status_code=401)

    body = await parse_json_body(request)
    if body is None:
        return JSONResponse({"detail": "Invalid JSON"}, status_code=400)

    url = str(body.get("url", "")).strip()
    host, username, password = parse_xtream_info(
        url, str(body.get("host", "")), str(body.get("username", "")), str(body.get("password", ""))
    )

    if host and username and password:
        if not is_safe_remote_http_url(host):
            return JSONResponse({"detail": "عنوان السيرفر غير صالح"}, status_code=400)
        try:
            api_url = f"{host}/player_api.php?username={urllib.parse.quote(username)}&password={urllib.parse.quote(password)}&action=get_live_categories"
            def _fetch_cats():
                req = urllib.request.Request(api_url, headers={"User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64)"})
                with urllib.request.urlopen(req, timeout=8) as r:
                    return json.loads(r.read().decode("utf-8", errors="ignore"))

            cats_data = await asyncio.to_thread(_fetch_cats)

            categories = []
            if isinstance(cats_data, list):
                for c in cats_data:
                    categories.append({
                        "id": str(c.get("category_id", "")),
                        "name": str(c.get("category_name", "")),
                        "count": int(c.get("stream_count", 0)) if c.get("stream_count") else None
                    })
            return JSONResponse({
                "success": True,
                "type": "xtream",
                "host": host,
                "username": username,
                "password": password,
                "categories": categories
            })
        except Exception:
            pass

    # Generic M3U Fallback
    if url:
        if not is_safe_remote_http_url(url):
            return JSONResponse({"detail": "رابط M3U غير صالح"}, status_code=400)
        try:
            def _fetch_m3u():
                req = urllib.request.Request(url, headers={"User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64)"})
                chs = []
                cur_i = None
                c_set = set()
                with urllib.request.urlopen(req, timeout=10) as r:
                    for idx, line_bytes in enumerate(r):
                        if idx > 2500 or len(chs) >= 200:
                            break
                        line = line_bytes.decode("utf-8", errors="ignore").strip()
                        if line.startswith("#EXTINF:"):
                            cur_i = line
                        elif line and not line.startswith("#") and cur_i:
                            logo_m = re.search(r'tvg-logo=["\']([^"\']*)["\']', cur_i)
                            logo = logo_m.group(1) if logo_m else ""
                            grp_m = re.search(r'group-title=["\']([^"\']*)["\']', cur_i)
                            group = grp_m.group(1) if grp_m else "عام"
                            name = cur_i.split(",")[-1].strip() or "قناة غير معنونة"
                            chs.append({"name": name, "group": group, "logo": logo, "url": line})
                            c_set.add(group)
                            cur_i = None
                return chs, c_set

            channels, cat_set = await asyncio.to_thread(_fetch_m3u)
            categories = [{"id": g, "name": g, "count": sum(1 for c in channels if c["group"] == g)} for g in sorted(cat_set)]
            return JSONResponse({
                "success": True,
                "type": "m3u",
                "categories": categories,
                "channels": channels
            })
        except Exception as err:
            return JSONResponse({"detail": f"تعذر جلب وفحص الرابط: {str(err)}"}, status_code=400)

    return JSONResponse({"detail": "يرجى إدخال رابط إكستريم صحيح أو بيانات السيرفر"}, status_code=400)

async def api_xtream_streams(request: Request):
    user = get_current_user(request)
    if not user or user.get("role") != "admin":
        return JSONResponse({"detail": "Unauthorized"}, status_code=401)

    body = await parse_json_body(request)
    if body is None:
        return JSONResponse({"detail": "Invalid JSON"}, status_code=400)

    host = str(body.get("host", "")).strip().rstrip("/")
    username = str(body.get("username", "")).strip()
    password = str(body.get("password", "")).strip()
    category_id = str(body.get("category_id", "")).strip()
    stream_ext = str(body.get("stream_ext", "ts")).strip()

    if not host or not username or not password:
        return JSONResponse({"detail": "بيانات السيرفر غير مكتملة"}, status_code=400)
    if not is_safe_remote_http_url(host):
        return JSONResponse({"detail": "عنوان السيرفر غير صالح"}, status_code=400)

    try:
        cat_param = f"&category_id={urllib.parse.quote(category_id)}" if category_id else ""
        api_url = f"{host}/player_api.php?username={urllib.parse.quote(username)}&password={urllib.parse.quote(password)}&action=get_live_streams{cat_param}"
        def _fetch_streams():
            req = urllib.request.Request(api_url, headers={"User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64)"})
            with urllib.request.urlopen(req, timeout=10) as r:
                return json.loads(r.read().decode("utf-8", errors="ignore"))

        streams_data = await asyncio.to_thread(_fetch_streams)

        res_channels = []
        if isinstance(streams_data, list):
            for item in streams_data:
                sid = item.get("stream_id")
                if not sid:
                    continue
                stream_url = f"{host}/live/{username}/{password}/{sid}.{stream_ext}"
                res_channels.append({
                    "name": str(item.get("name", f"Stream {sid}")).strip(),
                    "stream_id": sid,
                    "logo": item.get("stream_icon") or "",
                    "url": stream_url,
                    "category_id": category_id
                })
        return JSONResponse({"success": True, "channels": res_channels})
    except Exception as e:
        return JSONResponse({"detail": f"فشل جلب قنوات الباقة: {str(e)}"}, status_code=400)

async def api_xtream_import(request: Request):
    user = get_current_user(request)
    if not user or user.get("role") != "admin":
        return JSONResponse({"detail": "Unauthorized"}, status_code=401)

    body = await parse_json_body(request)
    if body is None:
        return JSONResponse({"detail": "Invalid JSON"}, status_code=400)

    channels = body.get("channels", [])
    if not isinstance(channels, list) or not channels:
        return JSONResponse({"detail": "لم يتم اختيار أي قنوات لإعادة البث"}, status_code=400)

    transcode_mode = str(body.get("transcode_mode", "copy")).strip().lower()
    buffer_duration = int(body.get("buffer_duration", 30))
    auto_restart = int(body.get("auto_restart", 1))
    start_immediately = bool(body.get("start_immediately", True))
    imp_ua = sanitize_http_header_value(body.get("http_user_agent", "")) or "VLC/3.0.18 LibVLC/3.0.18"
    imp_ref = sanitize_http_header_value(body.get("http_referer", ""))
    imp_orig = sanitize_http_header_value(body.get("http_origin", ""))
    imp_cookie = sanitize_http_header_value(body.get("http_cookie", ""))
    imp_drm = str(body.get("drm_clearkey", "") or "").strip()

    existing_channels = JsonDB.get_channels()
    existing_slugs = {c.get("slug") for c in existing_channels}

    to_create = []
    for ch in channels:
        if not isinstance(ch, dict):
            continue
        name = str(ch.get("name", "Channel")).strip()
        url = str(ch.get("url", "")).strip()
        if not url or not is_safe_stream_source_url(url):
            continue

        base_slug = StreamSupervisor.clean_slug(name)
        if not base_slug:
            base_slug = f"xtream_{int(time.time())}"

        slug = base_slug
        suffix = 1
        while slug in existing_slugs:
            slug = f"{base_slug}_{suffix}"
            suffix += 1
        existing_slugs.add(slug)

        drm_fields = _normalize_channel_drm_fields(body)
        to_create.append({
            "name": name,
            "slug": slug,
            "category": str(ch.get("category_name", ch.get("category", "مستورد")) or "مستورد").strip()[:60],
            "source_url": url,
            "transcode_mode": transcode_mode,
            "audio_codec": "copy" if transcode_mode == "copy" else "aac",
            "auto_restart": auto_restart,
            "logo_url": "",
            "logo_mode": "none",
            "overlay_text": "",
            "text_position": "top_right",
            "text_color": "white",
            "text_size": 26,
            "text_shadow": 0,
            "ticker_enabled": 0,
            "ticker_text": "",
            "enable_delogo": 0,
            "enable_blur": 0,
            "color_enhancement": "none",
            "aspect_ratio_mode": "pad",
            "voice_effect": "none",
            "buffer_duration": buffer_duration,
            "ultra_buffer": 1 if buffer_duration >= 60 else 0,
            "drm_clearkey": str(ch.get("drm_clearkey", imp_drm) or "").strip(),
            "http_user_agent": sanitize_http_header_value(ch.get("http_user_agent", "")) or imp_ua,
            "http_referer": sanitize_http_header_value(ch.get("http_referer", "")) or imp_ref,
            "http_origin": sanitize_http_header_value(ch.get("http_origin", "")) or imp_orig,
            "http_cookie": sanitize_http_header_value(ch.get("http_cookie", "")) or imp_cookie,
            **drm_fields,
        })

    imported_ids = JsonDB.create_channels_bulk(to_create)

    if start_immediately and imported_ids:
        def _bg_start_all(cids):
            for cid in cids:
                try:
                    StreamSupervisor.start_stream(cid)
                    time.sleep(0.08)
                except Exception:
                    pass
        threading.Thread(target=_bg_start_all, args=(list(imported_ids),), daemon=True).start()

    return JSONResponse({
        "success": True,
        "imported_count": len(imported_ids),
        "status": "success"
    })

async def api_delete_channel(request: Request):
    user = get_current_user(request)
    if not user or user.get("role") != "admin":
        return JSONResponse({"detail": "Unauthorized"}, status_code=401)

    cid = int(request.path_params["id"])
    ch = JsonDB.get_channel(cid)
    await asyncio.to_thread(StreamSupervisor.stop_stream, cid)
    JsonDB.delete_channel(cid)
    if ch and ch.get("slug"):
        ViewerTracker.clear_channel(StreamSupervisor.clean_slug(ch["slug"]))
    return JSONResponse({"status": "deleted"})

async def api_start_channel(request: Request):
    user = get_current_user(request)
    if not user or user.get("role") != "admin":
        return JSONResponse({"detail": "Unauthorized"}, status_code=401)

    cid = int(request.path_params["id"])
    success = await asyncio.to_thread(StreamSupervisor.start_stream, cid)
    return JSONResponse({"status": "started" if success else "failed"}, status_code=200 if success else 500)

async def api_stop_channel(request: Request):
    user = get_current_user(request)
    if not user or user.get("role") != "admin":
        return JSONResponse({"detail": "Unauthorized"}, status_code=401)

    cid = int(request.path_params["id"])
    await asyncio.to_thread(StreamSupervisor.stop_stream, cid)
    return JSONResponse({"status": "stopped"})

async def api_restart_channel(request: Request):
    user = get_current_user(request)
    if not user or user.get("role") != "admin":
        return JSONResponse({"detail": "Unauthorized"}, status_code=401)

    cid = int(request.path_params["id"])
    await asyncio.to_thread(StreamSupervisor.stop_stream, cid)
    await asyncio.sleep(0.5)
    success = await asyncio.to_thread(StreamSupervisor.start_stream, cid)
    return JSONResponse({"status": "restarted" if success else "failed"})

async def api_channel_logs(request: Request):
    user = get_current_user(request)
    if not user or user.get("role") != "admin":
        return JSONResponse({"detail": "Unauthorized"}, status_code=401)

    cid = int(request.path_params["id"])
    ch = JsonDB.get_channel(cid)
    if not ch:
        return JSONResponse({"detail": "Not found"}, status_code=404)
    slug = StreamSupervisor.clean_slug(ch["slug"])

    events = JsonDB.get_logs(cid, limit=30)

    log_file = os.path.join(LOGS_DIR, f"{slug}.log")
    def _read_tail() -> str:
        if not os.path.isfile(log_file):
            return ""
        try:
            with open(log_file, "rb") as f:
                f.seek(0, os.SEEK_END)
                size = f.tell()
                f.seek(max(0, size - 32768), os.SEEK_SET)
                tail_text = f.read().decode("utf-8", errors="ignore")
                return "\n".join(tail_text.splitlines()[-40:])
        except Exception:
            return ""

    file_tail = await asyncio.to_thread(_read_tail)

    formatted_events = "\n".join([f"[{e['timestamp']}] [{e['level']}] {e['message']}" for e in reversed(events)])
    combined = f"=== RECENT SYSTEM EVENTS ===\n{formatted_events}\n\n=== RECENT FFMPEG STDERR OUTPUT ===\n{file_tail}"
    return JSONResponse({"logs": combined})

async def api_list_users(request: Request):
    user = get_current_user(request)
    if not user or user.get("role") != "admin":
        return JSONResponse({"detail": "Unauthorized"}, status_code=401)

    rows = JsonDB.get_users()
    rows.sort(key=lambda x: x.get("id", 0))
    sessions = ViewerTracker.get_active_user_sessions()
    sanitized = []
    for r in rows:
        uname = r["username"]
        u_sess = sessions.get(uname, [])
        sanitized.append({
            "id": r["id"],
            "username": uname,
            "role": r.get("role", "viewer"),
            "status": r.get("status", "active"),
            "token": r.get("token", ""),
            "exp_date": r.get("exp_date", ""),
            "max_connections": int(r.get("max_connections", 0) or 0),
            "active_connections": len(u_sess),
            "is_valid": JsonDB.is_user_subscription_valid(r),
            "created_at": r.get("created_at", "")
        })
    return JSONResponse(sanitized)

async def api_create_user(request: Request):
    user = get_current_user(request)
    if not user or user.get("role") != "admin":
        return JSONResponse({"detail": "Unauthorized"}, status_code=401)

    body = await parse_json_body(request)
    if body is None:
        return JSONResponse({"detail": "Invalid JSON"}, status_code=400)

    username = str(body.get("username", "")).strip()
    password = str(body.get("password", "")).strip()
    role = str(body.get("role", "viewer")).strip().lower()
    if role not in ("admin", "viewer"):
        role = "viewer"
    exp_date = str(body.get("exp_date", "") or "").strip()[:10]
    try:
        max_connections = max(0, int(body.get("max_connections", 0) or 0))
    except Exception:
        max_connections = 0

    if not username or not password:
        return JSONResponse({"detail": "اسم المستخدم وكلمة المرور مطلوبان"}, status_code=400)
    if "|" in username or any(c.isspace() or ord(c) < 32 for c in username):
        return JSONResponse({"detail": "اسم المستخدم يحتوي على أحرف غير مسموحة"}, status_code=400)

    h, s = hash_password(password)
    t = secrets.token_hex(20)

    try:
        JsonDB.create_user(
            username, h, s, role=role, token=t,
            exp_date=exp_date, max_connections=max_connections
        )
        return JSONResponse({"status": "created"})
    except ValueError:
        return JSONResponse({"detail": "اسم المستخدم موجود بالفعل"}, status_code=400)

async def api_update_user(request: Request):
    user = get_current_user(request)
    if not user or user.get("role") != "admin":
        return JSONResponse({"detail": "Unauthorized"}, status_code=401)

    uid = int(request.path_params["id"])
    target = JsonDB.get_user_by_id(uid)
    if not target:
        return JSONResponse({"detail": "المستخدم غير موجود"}, status_code=404)

    body = await parse_json_body(request)
    if body is None:
        return JSONResponse({"detail": "Invalid JSON"}, status_code=400)

    updates = {}
    if "status" in body:
        st = str(body.get("status", "active")).strip().lower()
        if target["username"] == "admin" and st != "active":
            return JSONResponse({"detail": "لا يمكن تعطيل حساب المدير الأساسي"}, status_code=400)
        if st in ("active", "disabled"):
            updates["status"] = st

    if "role" in body:
        r = str(body.get("role", "viewer")).strip().lower()
        if target["username"] == "admin" and r != "admin":
            return JSONResponse({"detail": "لا يمكن تغيير رتبة المدير الأساسي"}, status_code=400)
        if r in ("admin", "viewer"):
            updates["role"] = r

    if "exp_date" in body:
        updates["exp_date"] = str(body.get("exp_date", "") or "").strip()[:10]

    if "max_connections" in body:
        try:
            updates["max_connections"] = max(0, int(body.get("max_connections", 0) or 0))
        except Exception:
            updates["max_connections"] = 0

    new_pass = str(body.get("password", "") or "").strip()
    if new_pass:
        if len(new_pass) < 4:
            return JSONResponse({"detail": "كلمة المرور قصيرة جداً"}, status_code=400)
        h, s = hash_password(new_pass)
        updates["password_hash"] = h
        updates["salt"] = s

    JsonDB.update_user_by_id(uid, updates)
    return JSONResponse({"status": "updated"})

async def api_regenerate_user_token(request: Request):
    user = get_current_user(request)
    if not user or user.get("role") != "admin":
        return JSONResponse({"detail": "Unauthorized"}, status_code=401)

    uid = int(request.path_params["id"])
    target = JsonDB.get_user_by_id(uid)
    if not target:
        return JSONResponse({"detail": "المستخدم غير موجود"}, status_code=404)

    new_tok = secrets.token_hex(20)
    JsonDB.update_user_by_id(uid, {"token": new_tok})
    return JSONResponse({"status": "updated", "token": new_tok})

async def api_user_sessions(request: Request):
    user = get_current_user(request)
    if not user or user.get("role") != "admin":
        return JSONResponse({"detail": "Unauthorized"}, status_code=401)
    return JSONResponse(ViewerTracker.get_active_user_sessions())

async def api_delete_user(request: Request):
    user = get_current_user(request)
    if not user or user.get("role") != "admin":
        return JSONResponse({"detail": "Unauthorized"}, status_code=401)

    uid = int(request.path_params["id"])
    users = JsonDB.get_users()
    target = next((u for u in users if u["id"] == uid), None)
    if target and target["username"] == "admin":
        return JSONResponse({"detail": "لا يمكن حذف حساب المدير الأساسي"}, status_code=400)
    JsonDB.delete_user(uid)
    return JSONResponse({"status": "deleted"})

async def api_change_password(request: Request):
    user = get_current_user(request)
    if not user or user.get("role") != "admin":
        return JSONResponse({"detail": "Unauthorized"}, status_code=401)

    body = await parse_json_body(request)
    if body is None:
        return JSONResponse({"detail": "Invalid JSON"}, status_code=400)

    new_pass = str(body.get("password", ""))
    if len(new_pass) < 6:
        return JSONResponse({"detail": "كلمة المرور يجب أن لا تقل عن 6 أحرف"}, status_code=400)

    h, s = hash_password(new_pass)
    JsonDB.update_user(user["username"], {"password_hash": h, "salt": s})
    return JSONResponse({"status": "password_changed"})

async def api_install_systemd(request: Request):
    user = get_current_user(request)
    if not user or user.get("role") != "admin":
        return JSONResponse({"detail": "Unauthorized"}, status_code=401)

    script_path = os.path.abspath(__file__)
    work_dir = os.path.dirname(script_path)
    py_exec = sys.executable
    service_content = f"""[Unit]
Description=IPTV Rebroadcast Panel Service
After=network.target

[Service]
Type=simple
WorkingDirectory={work_dir}
ExecStart="{py_exec}" "{script_path}" --port {SERVER_PORT}
Restart=always
RestartSec=5
LimitNOFILE=65535

[Install]
WantedBy=multi-user.target
"""
    service_file = "/etc/systemd/system/iptv-panel.service"
    local_backup = os.path.join(work_dir, "iptv-panel.service")

    with open(local_backup, "w", encoding="utf-8") as f:
        f.write(service_content)

    msg = f"✓ Service configuration file saved to:\n  {local_backup}\n\n"

    can_write = False
    try:
        with open(service_file, "w", encoding="utf-8") as f:
            f.write(service_content)
        can_write = True
    except PermissionError:
        can_write = False

    if can_write:
        try:
            def _activate_systemd():
                subprocess.check_call(["systemctl", "daemon-reload"])
                subprocess.check_call(["systemctl", "enable", "iptv-panel.service"])
                subprocess.check_call(["systemctl", "start", "iptv-panel.service"])
            await asyncio.to_thread(_activate_systemd)
            msg += "✓ Service installed and activated via systemctl successfully!\nYour panel will now run automatically on VPS boot."
        except Exception as e:
            msg += f"Service file written to {service_file}, but systemctl execution reported: {e}\nRun manually: sudo systemctl enable --now iptv-panel"
    else:
        msg += "NOTE: Root privileges required to write directly to /etc/systemd/system/.\nTo activate, run the following commands in your SSH terminal:\n\n"
        msg += f'sudo cp "{local_backup}" /etc/systemd/system/iptv-panel.service\n'
        msg += "sudo systemctl daemon-reload\n"
        msg += "sudo systemctl enable --now iptv-panel.service"

    return JSONResponse({"message": msg})

async def api_get_settings(request: Request):
    user = get_current_user(request)
    if not user or user.get("role") != "admin":
        return JSONResponse({"detail": "Unauthorized"}, status_code=401)

    tz_offset = JsonDB.get_setting("timezone_offset", "3")
    effective_domain = JsonDB.get_setting("custom_domain", "").strip() or CUSTOM_DOMAIN
    return JSONResponse({
        "custom_domain": effective_domain,
        "cloudflare_tunnel_token": JsonDB.get_setting("cloudflare_tunnel_token", ""),
        "cloudflare_status": CloudflareTunnelManager.get_status(),
        "require_stream_token": JsonDB.get_setting("require_stream_token", "0"),
        "allowed_embed_domains": JsonDB.get_setting("allowed_embed_domains", ""),
        "telegram_bot_token": JsonDB.get_setting("telegram_bot_token", ""),
        "telegram_chat_id": JsonDB.get_setting("telegram_chat_id", ""),
        "alert_webhook_url": JsonDB.get_setting("alert_webhook_url", ""),
        "server_port": JsonDB.get_setting("server_port", str(SERVER_PORT)),
        "timezone_offset": tz_offset,
        "scheduler_gmt_offset": tz_offset,
        "vps_ip": VPS_PUBLIC_IP
    })

async def api_update_settings(request: Request):
    user = get_current_user(request)
    if not user or user.get("role") != "admin":
        return JSONResponse({"detail": "Unauthorized"}, status_code=401)

    body = await parse_json_body(request)
    if body is None:
        return JSONResponse({"detail": "Invalid JSON"}, status_code=400)

    if "alert_webhook_url" in body:
        wh = str(body.get("alert_webhook_url", "") or "").strip()
        if wh and not is_safe_remote_http_url(wh):
            return JSONResponse({"detail": "رابط Webhook غير صالح أو غير مسموح"}, status_code=400)
        JsonDB.set_setting("alert_webhook_url", wh)

    if "custom_domain" in body:
        domain = str(body.get("custom_domain", "")).strip()
        JsonDB.set_setting("custom_domain", domain)

    cf_changed = False
    if "cloudflare_tunnel_token" in body:
        token = str(body.get("cloudflare_tunnel_token", "")).strip()
        old_tok = JsonDB.get_setting("cloudflare_tunnel_token", "").strip()
        JsonDB.set_setting("cloudflare_tunnel_token", token)
        cf_changed = (token != old_tok)

    if "require_stream_token" in body:
        val = body.get("require_stream_token")
        flag = "1" if str(val).strip().lower() in ("1", "true", "yes", "on") else "0"
        JsonDB.set_setting("require_stream_token", flag)

    if "allowed_embed_domains" in body:
        domains_raw = str(body.get("allowed_embed_domains", "") or "").strip()
        JsonDB.set_setting("allowed_embed_domains", domains_raw)

    if "telegram_bot_token" in body:
        JsonDB.set_setting("telegram_bot_token", str(body.get("telegram_bot_token", "") or "").strip())

    if "telegram_chat_id" in body:
        JsonDB.set_setting("telegram_chat_id", str(body.get("telegram_chat_id", "") or "").strip())

    if cf_changed and body.get("restart_tunnel", True):
        await asyncio.to_thread(CloudflareTunnelManager.restart)

    return JSONResponse({"status": "updated", "message": "تم حفظ الإعدادات بنجاح"})

async def api_test_alert(request: Request):
    user = get_current_user(request)
    if not user or user.get("role") != "admin":
        return JSONResponse({"detail": "Unauthorized"}, status_code=401)

    ok, detail = await asyncio.to_thread(
        AlertManager.send_alert_sync,
        "✅ تنبيه تجريبي من لوحة البث: نظام التنبيهات يعمل بنجاح."
    )
    if not ok:
        return JSONResponse({"detail": detail}, status_code=400)
    return JSONResponse({"status": "sent", "message": detail})

async def api_restart_cloudflare(request: Request):
    user = get_current_user(request)
    if not user or user.get("role") != "admin":
        return JSONResponse({"detail": "Unauthorized"}, status_code=401)

    status = await asyncio.to_thread(CloudflareTunnelManager.restart)
    return JSONResponse({"status": "restarted", "cloudflare_status": status})

async def api_backup_export(request: Request):
    user = get_current_user(request)
    if not user or user.get("role") != "admin":
        return JSONResponse({"detail": "Unauthorized"}, status_code=401)

    backup = JsonDB.export_backup()
    data = json.dumps(backup, ensure_ascii=False, indent=2)
    fname = f"iptv_backup_{datetime.now().strftime('%Y%m%d_%H%M%S')}.json"
    return Response(
        data,
        media_type="application/json; charset=utf-8",
        headers={"Content-Disposition": f'attachment; filename="{fname}"'}
    )

async def api_backup_restore(request: Request):
    user = get_current_user(request)
    if not user or user.get("role") != "admin":
        return JSONResponse({"detail": "Unauthorized"}, status_code=401)

    body = await parse_json_body(request)
    if body is None:
        return JSONResponse({"detail": "ملف النسخة الاحتياطية غير صالح (JSON invalid)"}, status_code=400)

    try:
        await asyncio.to_thread(StreamSupervisor.shutdown_all)
        summary = JsonDB.restore_backup(body)
        return JSONResponse({"status": "restored", "summary": summary, "message": "تمت استعادة النسخة الاحتياطية بنجاح"})
    except ValueError as e:
        return JSONResponse({"detail": str(e)}, status_code=400)
    except Exception as e:
        return JSONResponse({"detail": f"فشلت الاستعادة: {str(e)}"}, status_code=500)

# Scheduler API Endpoints
async def api_list_scheduler_events(request: Request):
    user = get_current_user(request)
    if not user or user.get("role") != "admin":
        return JSONResponse({"detail": "Unauthorized"}, status_code=401)

    events = JsonDB.get_scheduler_events()
    channels = {c["id"]: c["name"] for c in JsonDB.get_channels()}
    for ev in events:
        ev["channel_name"] = channels.get(ev.get("channel_id"), f"Channel #{ev.get('channel_id')}")

    tz_offset = JsonDB.get_setting("timezone_offset", "3")
    current_time_str = SchedulerSupervisor.get_current_time().strftime("%Y-%m-%d %H:%M")

    return JSONResponse({
        "events": events,
        "timezone_offset": tz_offset,
        "current_time": current_time_str
    })

async def api_create_scheduler_event(request: Request):
    user = get_current_user(request)
    if not user or user.get("role") != "admin":
        return JSONResponse({"detail": "Unauthorized"}, status_code=401)

    body = await parse_json_body(request)
    if body is None:
        return JSONResponse({"detail": "Invalid JSON"}, status_code=400)

    cid = body.get("channel_id")
    title = str(body.get("title", "")).strip()
    source_url = str(body.get("source_url", "")).strip()
    start_time = str(body.get("start_time", "")).strip()
    end_time = str(body.get("end_time", "")).strip()

    if not cid or not title or not source_url or not start_time or not end_time:
        return JSONResponse({"detail": "جميع الحقول مطلوبة للجدولة"}, status_code=400)
    if not is_safe_stream_source_url(source_url):
        return JSONResponse({"detail": "رابط بث الحدث غير صالح"}, status_code=400)

    eid = JsonDB.create_scheduler_event({
        "channel_id": cid,
        "title": title,
        "source_url": source_url,
        "start_time": start_time,
        "end_time": end_time
    })
    return JSONResponse({"status": "created", "id": eid})

async def api_delete_scheduler_event(request: Request):
    user = get_current_user(request)
    if not user or user.get("role") != "admin":
        return JSONResponse({"detail": "Unauthorized"}, status_code=401)

    eid = int(request.path_params["id"])
    JsonDB.delete_scheduler_event(eid)
    return JSONResponse({"status": "deleted"})

async def api_update_scheduler_settings(request: Request):
    user = get_current_user(request)
    if not user or user.get("role") != "admin":
        return JSONResponse({"detail": "Unauthorized"}, status_code=401)

    body = await parse_json_body(request)
    if body is None:
        return JSONResponse({"detail": "Invalid JSON"}, status_code=400)

    tz_val = body.get("timezone_offset", body.get("gmt_offset"))
    if tz_val is not None:
        try:
            tz_int = max(-12, min(14, int(tz_val)))
            JsonDB.set_setting("timezone_offset", str(tz_int))
        except Exception:
            return JSONResponse({"detail": "قيمة التوقيت غير صالحة"}, status_code=400)
    return JSONResponse({"status": "updated"})

# ==============================================================================
# 12. HLS PLAYBACK & M3U GENERATION ENGINE (PROTECTED STREAMING)
# ==============================================================================

def _rewrite_m3u8_with_token(m3u8_text: str, token: str = "", drm_key: str = "", path_prefix: str = "") -> str:
    params = []
    if token:
        params.append(f"token={urllib.parse.quote(token, safe='')}")
    if drm_key:
        params.append(f"key={urllib.parse.quote(drm_key, safe='')}")
    qs = "&".join(params)
    prefix = path_prefix.rstrip("/") if path_prefix else ""
    if not qs and not prefix:
        return m3u8_text

    def _transform_uri(uri: str) -> str:
        out = uri
        if prefix and not uri.startswith(("http://", "https://", "/")):
            out = f"{prefix}/{uri.lstrip('/')}"
        if qs:
            sep = "&" if "?" in out else "?"
            out = f"{out}{sep}{qs}"
        return out

    out_lines = []
    for line in m3u8_text.splitlines():
        s = line.strip()
        if s.startswith("#EXT-X-KEY:") and 'URI="' in s:
            out_lines.append(re.sub(r'URI="([^"]+)"', lambda m: f'URI="{_transform_uri(m.group(1))}"', line))
        elif s and not s.startswith("#"):
            out_lines.append(_transform_uri(s))
        else:
            out_lines.append(line)
    return "\n".join(out_lines)

def _host_matches_list(candidate_url_or_host: str, allowed_raw: str) -> bool:
    if not candidate_url_or_host:
        return False
    try:
        req_host = (urllib.parse.urlparse(candidate_url_or_host).hostname or candidate_url_or_host).lower().split(":")[0]
    except Exception:
        req_host = ""
    if not req_host:
        return False
    for item in re.split(r"[\s,;]+", allowed_raw):
        h = item.strip().lower()
        if not h:
            continue
        if h.startswith("http://") or h.startswith("https://"):
            h = (urllib.parse.urlparse(h).hostname or "").lower()
        else:
            h = h.split("/")[0].split(":")[0]
        if h and (req_host == h or req_host.endswith("." + h)):
            return True
    return False

def _is_embed_domain_allowed(request: Request, has_valid_token: bool = False) -> bool:
    """Optional hotlink protection for web embeds; allows everything when allowed_embed_domains is empty."""
    allowed_raw = JsonDB.get_setting("allowed_embed_domains", "").strip()
    if not allowed_raw or has_valid_token:
        return True

    origin_or_ref = request.headers.get("origin") or request.headers.get("referer") or ""
    if not origin_or_ref:
        return True

    extra = []
    cur_domain = JsonDB.get_setting("custom_domain", "").strip() or CUSTOM_DOMAIN
    if cur_domain:
        extra.append(cur_domain)
    hdr_host = (request.headers.get("host", "").split(":")[0] or "").strip()
    if hdr_host:
        extra.append(hdr_host)
    combined = ",".join([allowed_raw] + extra)
    return _host_matches_list(origin_or_ref, combined)

async def _authorize_live_request(request: Request, clean_slug: str):
    """Shared auth & channel-level DRM/UA/Referer check for HLS playlists, segments, and drm.key."""
    client_ip = get_client_ip(request)
    token = request.query_params.get("token")
    drm_key_param = (request.query_params.get("key") or request.headers.get("x-drm-key") or "").strip()
    authed_user = getattr(request.state, "xtream_user", None)
    dash_user = get_current_user(request)

    if token:
        authed_user = JsonDB.get_user_by_token(token)
        if not authed_user:
            return None, None, "", "", client_ip, Response("Invalid, disabled, or expired stream access token", status_code=403)
        if not ViewerTracker.is_user_connection_allowed(authed_user["username"], client_ip, authed_user.get("max_connections", 0)):
            return None, None, "", "", client_ip, Response("Maximum concurrent connections reached for this account", status_code=429)
    elif not authed_user:
        if JsonDB.get_setting("require_stream_token", "0").strip() == "1":
            if not dash_user:
                return None, None, "", "", client_ip, Response("Stream access token required", status_code=403)
            authed_user = dash_user

    if not _is_embed_domain_allowed(request, has_valid_token=bool(authed_user)):
        return None, None, "", "", client_ip, Response("Embedding from this domain is not allowed", status_code=403)

    ch = JsonDB.get_channel_by_slug(clean_slug) if clean_slug else None
    is_admin_preview = bool(dash_user and dash_user.get("role") == "admin")
    if ch and not is_admin_preview:
        req_ua = str(ch.get("output_required_ua", "") or "").strip()
        if req_ua:
            client_ua = request.headers.get("user-agent", "")
            if req_ua.lower() not in client_ua.lower():
                return None, None, "", "", client_ip, Response("Required User-Agent does not match", status_code=403)

        req_ref = str(ch.get("output_required_referer", "") or "").strip()
        if req_ref:
            origin_or_ref = request.headers.get("referer") or request.headers.get("origin") or ""
            if not _host_matches_list(origin_or_ref, req_ref):
                return None, None, "", "", client_ip, Response("Required Referer/Domain does not match", status_code=403)

        req_secret = str(ch.get("output_drm_secret", "") or "").strip()
        if req_secret:
            if not drm_key_param or not hmac.compare_digest(drm_key_param, req_secret):
                return None, None, "", "", client_ip, Response("DRM access key/settings required for this stream", status_code=403)

    return authed_user, ch, (token or ""), drm_key_param, client_ip, None

async def serve_live_drm_key(request: Request):
    """Serves AES-128 decryption key for DRM-protected channels after verifying locks."""
    if request.method == "OPTIONS":
        return Response("", status_code=200, headers={
            "Access-Control-Allow-Origin": "*",
            "Access-Control-Allow-Methods": "GET, OPTIONS",
            "Access-Control-Allow-Headers": "*"
        })

    clean_slug = StreamSupervisor.clean_slug(request.path_params.get("slug", ""))
    if not clean_slug:
        return Response("Not found", status_code=404)

    _, ch, _, _, _, err_resp = await _authorize_live_request(request, clean_slug)
    if err_resp is not None:
        return err_resp

    if not ch or not bool(ch.get("output_drm_enabled", 0)):
        return Response("DRM not enabled for this channel", status_code=404)

    drm_base = os.path.abspath(os.path.join(DATA_DIR, "drm_keys"))
    key_bin = os.path.abspath(os.path.join(drm_base, clean_slug, "drm.key"))
    if not os.path.isfile(key_bin):
        StreamSupervisor.prepare_output_drm(ch)
    if not os.path.isfile(key_bin):
        return Response("DRM key unavailable", status_code=404)

    with open(key_bin, "rb") as kf:
        key_bytes = kf.read(16)

    return Response(
        key_bytes,
        media_type="application/octet-stream",
        headers={
            "Cache-Control": "no-cache, no-store, must-revalidate",
            "Access-Control-Allow-Origin": "*",
            "Access-Control-Allow-Methods": "GET, OPTIONS",
            "Access-Control-Allow-Headers": "*"
        }
    )

async def serve_live_stream(request: Request):
    """
    Serves HLS playlists (.m3u8) and video segments (.ts).
    Strictly verifies directory boundaries to prevent path traversal attacks.
    Completely conceals upstream provider URLs.
    """
    if request.method == "OPTIONS":
        return Response("", status_code=200, headers={
            "Access-Control-Allow-Origin": "*",
            "Access-Control-Allow-Methods": "GET, OPTIONS",
            "Access-Control-Allow-Headers": "*"
        })

    slug = request.path_params.get("slug", "")
    filename = request.path_params.get("filename", "index.m3u8")

    clean_slug = StreamSupervisor.clean_slug(slug)
    clean_filename = os.path.basename(filename)
    if not clean_slug or not clean_filename:
        return Response("Stream not found.", status_code=404)

    authed_user, ch, token, drm_key_param, client_ip, err_resp = await _authorize_live_request(request, clean_slug)
    if err_resp is not None:
        return err_resp

    base_check = os.path.abspath(STREAMS_DIR)
    target_path = os.path.abspath(os.path.join(base_check, clean_slug, clean_filename))

    try:
        in_bounds = (os.path.commonpath([base_check, target_path]) == base_check)
    except ValueError:
        in_bounds = False

    if not in_bounds or not os.path.isfile(target_path):
        return Response("Stream segment or playlist not available yet.", status_code=404)

    content_type = "video/MP2T" if clean_filename.endswith(".ts") else "application/vnd.apple.mpegurl"
    cache_control = "max-age=60" if clean_filename.endswith(".ts") else "no-cache, no-store, must-revalidate"

    # Record active viewer heartbeat
    ViewerTracker.record_activity(clean_slug, client_ip, username=authed_user.get("username") if authed_user else None)

    cors_headers = {
        "Cache-Control": cache_control,
        "Access-Control-Allow-Origin": "*",
        "Access-Control-Allow-Methods": "GET, OPTIONS",
        "Access-Control-Allow-Headers": "*"
    }

    quality_tag = str(ch.get("transcode_mode", "default") if ch else "default")
    m_abr = re.match(r"stream_(\d+)", clean_filename)
    if m_abr:
        quality_tag = f"abr_{m_abr.group(1)}"

    hls_prefix = getattr(request.state, "hls_path_prefix", "")
    if (token or drm_key_param or hls_prefix) and clean_filename.endswith(".m3u8"):
        def _read_m3u8() -> str:
            with open(target_path, "r", encoding="utf-8", errors="ignore") as f:
                return f.read()
        try:
            m3u8_content = await asyncio.to_thread(_read_m3u8)
            rewritten = _rewrite_m3u8_with_token(m3u8_content, token=token, drm_key=drm_key_param, path_prefix=hls_prefix)
            P2PManager.record_vps_http_bytes(clean_slug, len(rewritten.encode("utf-8", errors="ignore")), quality=quality_tag)
            return Response(rewritten, media_type=content_type, headers=cors_headers)
        except Exception:
            pass

    try:
        P2PManager.record_vps_http_bytes(clean_slug, os.path.getsize(target_path), quality=quality_tag)
    except Exception:
        pass

    return FileResponse(
        target_path,
        media_type=content_type,
        headers=cors_headers
    )

def get_base_url(request: Request) -> str:
    custom_domain = JsonDB.get_setting("custom_domain", "").strip() or CUSTOM_DOMAIN
    if custom_domain:
        if not custom_domain.startswith("http://") and not custom_domain.startswith("https://"):
            custom_domain = "https://" + custom_domain
        return custom_domain.rstrip("/")
    host = request.headers.get("host", "")
    scheme = "https" if request.url.scheme == "https" or request.headers.get("x-forwarded-proto") == "https" else "http"
    if host:
        return f"{scheme}://{host}"
    return f"http://{VPS_PUBLIC_IP}:{SERVER_PORT}"

async def generate_m3u_playlist(request: Request):
    """
    Generates standard M3U8 IPTV playlist compatible with all players.
    If username & password are supplied and Xtream proxy is active, serves
    a complete rewritten M3U playlist of all upstream categories and channels
    where EVERY link points to the user's domain and local panel proxy.
    """
    token = request.query_params.get("token")
    username = request.query_params.get("username", "").strip()
    password = request.query_params.get("password", "").strip()
    base_url = get_base_url(request)

    # 1. Full Xtream M3U Playlist Rewriting
    if username and password:
        if not XtreamProxyManager.authenticate(username, password):
            return Response("Unauthorized: Invalid username or password", status_code=401)

        cfg = XtreamProxyManager.get_config()
        if cfg["enabled"] and cfg["host"] and is_safe_remote_http_url(cfg["host"]):
            req_output = request.query_params.get("output", "").strip().lower()
            upstream_url = f"{cfg['host']}/get.php?username={urllib.parse.quote(cfg['username'])}&password={urllib.parse.quote(cfg['password'])}&type=m3u_plus"
            if req_output in ("m3u8", "ts", "mpegts"):
                upstream_url += f"&output={urllib.parse.quote(req_output)}"
            local_ext = "ts" if req_output in ("ts", "mpegts") else "m3u8"
            u_enc = urllib.parse.quote(username, safe="")
            p_enc = urllib.parse.quote(password, safe="")

            async def m3u_streamer():
                local_channels = JsonDB.get_channels()
                sent_local = False
                client = XtreamProxyManager.get_client()
                resp = None
                try:
                    req = client.build_request("GET", upstream_url, headers={"User-Agent": cfg["user_agent"], "Accept": "*/*"})
                    resp = await client.send(req, stream=True)
                    if resp.status_code == 200:
                        async for line in resp.aiter_lines():
                            stripped = line.strip()
                            if stripped.startswith("#EXTM3U"):
                                yield line + "\n"
                                if not sent_local:
                                    for ch in local_channels:
                                        name = ch.get("name", "Channel")
                                        slug = ch.get("slug", "")
                                        stream_url = f"{base_url}/live/{u_enc}/{p_enc}/{slug}.{local_ext}"
                                        yield f'#EXTINF:-1 tvg-id="{slug}" tvg-name="{name}" group-title="⭐ قنوات اللوحة الخاصة",{name}\n'
                                        yield f"{stream_url}\n"
                                    sent_local = True
                                continue

                            if stripped and not stripped.startswith("#"):
                                m = re.match(r'https?://[^/\s]+(?:/(live|movie|series))?/[^/\s]+/[^/\s]+/([^\s]+)', stripped)
                                if m:
                                    stype = m.group(1) or "live"
                                    spec = m.group(2)
                                    if stype == "live" and req_output == "m3u8" and spec.lower().endswith(".ts"):
                                        spec = spec[:-3] + ".m3u8"
                                    elif stype == "live" and req_output in ("ts", "mpegts") and spec.lower().endswith(".m3u8"):
                                        spec = spec[:-5] + ".ts"
                                    yield f"{base_url}/{stype}/{u_enc}/{p_enc}/{spec}\n"
                                else:
                                    yield line + "\n"
                            else:
                                yield line + "\n"
                except Exception as e:
                    print(f"[!] Error in M3U stream: {e}")
                finally:
                    if resp is not None:
                        try:
                            await resp.aclose()
                        except Exception:
                            pass

            return StreamingResponse(
                m3u_streamer(),
                media_type="audio/x-mpegurl; charset=utf-8",
                headers={
                    "Content-Disposition": 'inline; filename="playlist.m3u"',
                    "Access-Control-Allow-Origin": "*"
                }
            )

    # 2. Local channels playlist
    if token:
        user = JsonDB.get_user_by_token(token)
        if not user:
            return Response("Invalid, disabled, or expired stream access token", status_code=403)
    elif JsonDB.get_setting("require_stream_token", "0").strip() == "1":
        if not get_current_user(request):
            return Response("Stream access token required", status_code=403)

    m3u_lines = [f'#EXTM3U x-tvg-url="{base_url}/xmltv.php"']
    channels = JsonDB.get_channels()
    channels.sort(key=lambda x: (int(x.get("sort_order", 0) or 0), int(x.get("id", 0) or 0)))
    for ch in channels:
        name = re.sub(r'[\r\n"]+', " ", str(ch.get("name", "Channel"))).strip()
        slug = ch["slug"]
        cat = re.sub(r'[\r\n"]+', " ", str(ch.get("category", "عام") or "عام")).strip()
        epg_id = re.sub(r'[\r\n"]+', " ", str(ch.get("epg_id", "") or slug)).strip()
        logo = re.sub(r'[\r\n"]+', "", str(ch.get("logo_url", "") or "")).strip()
        stream_url = f"{base_url}/live/{slug}/index.m3u8"
        if token:
            stream_url += f"?token={urllib.parse.quote(token, safe='')}"
        logo_attr = f' tvg-logo="{logo}"' if logo.startswith(("http://", "https://")) else ""
        m3u_lines.append(f'#EXTINF:-1 tvg-id="{epg_id}" tvg-name="{name}"{logo_attr} group-title="{cat}",{name}')
        m3u_lines.append(stream_url)

    content = "\n".join(m3u_lines)
    return Response(
        content,
        media_type="audio/x-mpegurl; charset=utf-8",
        headers={
            "Content-Disposition": 'inline; filename="playlist.m3u"',
            "Access-Control-Allow-Origin": "*"
        }
    )

def _build_local_xtream_categories():
    channels = JsonDB.get_channels()
    cats_ordered = []
    seen = set()
    for ch in sorted(channels, key=lambda x: (int(x.get("sort_order", 0) or 0), int(x.get("id", 0) or 0))):
        cat = str(ch.get("category", "عام") or "عام").strip()
        if cat not in seen:
            seen.add(cat)
            cats_ordered.append(cat)
    if not cats_ordered or cats_ordered == ["عام"]:
        return [{"category_id": "99999", "category_name": "⭐ قنوات اللوحة الخاصة", "parent_id": 0}], {"عام": "99999"}
    cats_out = []
    cat_map = {}
    for idx, cat_name in enumerate(cats_ordered, start=1):
        cid = "99999" if idx == 1 and cat_name == "عام" else str(99900 + idx)
        cats_out.append({"category_id": cid, "category_name": f"⭐ {cat_name}", "parent_id": 0})
        cat_map[cat_name] = cid
    return cats_out, cat_map

def _build_local_xtream_streams(cat_map: Dict[str, str], cat_filter: str = "") -> List[dict]:
    channels = sorted(JsonDB.get_channels(), key=lambda x: (int(x.get("sort_order", 0) or 0), int(x.get("id", 0) or 0)))
    streams = []
    for ch in channels:
        cat_name = str(ch.get("category", "عام") or "عام").strip()
        cid = cat_map.get(cat_name, "99999")
        if cat_filter and cat_filter != cid:
            continue
        streams.append({
            "num": ch["id"],
            "name": ch["name"],
            "stream_type": "live",
            "stream_id": ch["id"],
            "stream_icon": ch.get("logo_url") or "",
            "epg_channel_id": ch.get("epg_id") or ch.get("slug", ""),
            "added": "1636646897",
            "category_id": cid,
            "custom_sid": "",
            "tv_archive": 0,
            "direct_source": "",
            "tv_archive_duration": 0
        })
    return streams

def _format_xtream_exp_date(user_rec: Optional[dict]) -> str:
    if not user_rec:
        return "1807965810"
    exp = str(user_rec.get("exp_date", "") or "").strip()
    if not exp:
        return "1807965810"
    if exp.isdigit():
        return exp
    try:
        dt = datetime.strptime(exp[:10] + " 23:59:59", "%Y-%m-%d %H:%M:%S")
        return str(int(dt.timestamp()))
    except Exception:
        return "1807965810"

async def serve_xmltv_epg(request: Request):
    """Generates XMLTV EPG guide (/xmltv.php) from local channels and scheduled events."""
    from xml.sax.saxutils import escape as xml_escape

    token = request.query_params.get("token")
    if token:
        if not JsonDB.get_user_by_token(token):
            return Response("Invalid or expired token", status_code=403)
    elif JsonDB.get_setting("require_stream_token", "0").strip() == "1":
        if not get_current_user(request):
            u = request.query_params.get("username", "").strip()
            p = request.query_params.get("password", "").strip()
            if not (u and p and XtreamProxyManager.resolve_user(u, p)):
                return Response("Unauthorized", status_code=401)

    tz_val = JsonDB.get_setting("timezone_offset", "3")
    try:
        tz_int = int(tz_val)
    except Exception:
        tz_int = 3
    tz_sign = "+" if tz_int >= 0 else "-"
    tz_str = f"{tz_sign}{abs(tz_int):02d}00"

    channels = sorted(JsonDB.get_channels(), key=lambda x: (int(x.get("sort_order", 0) or 0), int(x.get("id", 0) or 0)))
    ch_map = {c["id"]: c for c in channels}
    events = JsonDB.get_scheduler_events()

    lines = ['<?xml version="1.0" encoding="UTF-8"?>', '<tv generator-info-name="IPTV Rebroadcast Panel">']
    for c in channels:
        epg_id = xml_escape(str(c.get("epg_id") or c.get("slug", "")))
        cname = xml_escape(str(c.get("name", "")))
        lines.append(f'  <channel id="{epg_id}">')
        lines.append(f'    <display-name>{cname}</display-name>')
        logo = str(c.get("logo_url", "") or "").strip()
        if logo.startswith(("http://", "https://")):
            lines.append(f'    <icon src="{xml_escape(logo)}" />')
        lines.append('  </channel>')

    def _to_xmltv_ts(dt_str: str) -> Optional[str]:
        norm = SchedulerSupervisor._normalize_dt_str(dt_str)
        for fmt in ("%Y-%m-%d %H:%M:%S", "%Y-%m-%d %H:%M"):
            try:
                return datetime.strptime(norm, fmt).strftime("%Y%m%d%H%M%S")
            except Exception:
                continue
        return None

    for ev in events:
        ch = ch_map.get(ev.get("channel_id"))
        if not ch:
            continue
        s_ts = _to_xmltv_ts(ev.get("start_time", ""))
        e_ts = _to_xmltv_ts(ev.get("end_time", ""))
        if not s_ts or not e_ts:
            continue
        epg_id = xml_escape(str(ch.get("epg_id") or ch.get("slug", "")))
        title = xml_escape(str(ev.get("title", "Live Event")))
        lines.append(f'  <programme start="{s_ts} {tz_str}" stop="{e_ts} {tz_str}" channel="{epg_id}">')
        lines.append(f'    <title lang="ar">{title}</title>')
        lines.append('  </programme>')

    lines.append('</tv>')
    return Response("\n".join(lines), media_type="application/xml; charset=utf-8", headers={"Access-Control-Allow-Origin": "*"})

# ==============================================================================
# XTREAM CODES API & STREAM PROXY ENDPOINTS
# ==============================================================================

def _sanitize_xtream_payload(data: Any) -> Any:
    if isinstance(data, list):
        cleaned = []
        for item in data:
            if isinstance(item, dict) and item.get("direct_source"):
                copy_item = dict(item)
                copy_item["direct_source"] = ""
                cleaned.append(copy_item)
            else:
                cleaned.append(item)
        return cleaned
    return data

async def xtream_player_api(request: Request):
    """
    Full Xtream Codes Player API Implementation.
    Compatible with IPTV Smarters Pro, TiviMate, XCIPTV, OTT Navigator, and VLC.
    """
    params = dict(request.query_params)
    if request.method == "POST":
        try:
            form = await request.form()
            for k, v in form.items():
                if k not in params or not params[k]:
                    params[k] = str(v)
        except Exception:
            pass
        if not params.get("username"):
            body = await parse_json_body(request)
            if body:
                for k, v in body.items():
                    if k not in params or not params[k]:
                        params[k] = str(v)

    client_ip = get_client_ip(request)
    rate_key = f"xtream:{client_ip}"
    if RateLimiter.is_blocked(rate_key, max_attempts=20, window=60):
        return JSONResponse({"user_info": {"auth": 0, "message": "Too many failed attempts"}}, status_code=429)

    username = params.get("username", "").strip()
    password = params.get("password", "").strip()
    action = params.get("action", "").strip()

    authed_user = XtreamProxyManager.resolve_user(username, password) if (username and password) else None
    if not authed_user:
        RateLimiter.record_failure(rate_key, window=60)
        return JSONResponse({"user_info": {"auth": 0, "message": "Invalid or expired username/password"}})

    RateLimiter.reset(rate_key)
    base_url = get_base_url(request)
    parsed = urllib.parse.urlparse(base_url)
    domain_host = parsed.hostname or "localhost"
    scheme = parsed.scheme or "http"
    port = parsed.port or (443 if scheme == "https" else int(SERVER_PORT))

    mc_val = int(authed_user.get("max_connections", 0) or 0)
    active_cons = ViewerTracker.get_user_active_count(username)
    user_info = {
        "username": username,
        "password": password,
        "message": "Connected to Xtream Rebroadcast Server",
        "auth": 1,
        "status": "Active",
        "exp_date": _format_xtream_exp_date(authed_user),
        "is_trial": "0",
        "active_cons": str(active_cons),
        "created_at": "1636646897",
        "max_connections": str(mc_val if mc_val > 0 else 999),
        "allowed_output_formats": ["m3u8", "ts", "rtmp"]
    }
    server_info = {
        "url": domain_host,
        "port": str(port),
        "https_port": "443" if scheme == "https" else str(port),
        "server_protocol": scheme,
        "rtmp_server": "",
        "timezone": "UTC",
        "timestamp_now": int(time.time()),
        "time_now": time.strftime("%Y-%m-%d %H:%M:%S"),
        "process": True
    }

    if not action:
        return JSONResponse({"user_info": user_info, "server_info": server_info})

    local_cats, cat_map = _build_local_xtream_categories()
    local_cat_ids = set(cat_map.values()) | {"99999"}

    cfg = XtreamProxyManager.get_config()
    if not cfg["enabled"]:
        if action == "get_live_categories":
            return JSONResponse(local_cats)
        elif action == "get_live_streams":
            cat_id = str(params.get("category_id", "")).strip()
            if cat_id == "99999" and "99999" not in cat_map.values():
                cat_id = ""
            return JSONResponse(_build_local_xtream_streams(cat_map, cat_filter=cat_id))
        return JSONResponse([])

    extra_params = {k: v for k, v in params.items() if k not in ("username", "password", "action")}
    data = await XtreamProxyManager.query_upstream_api(action, extra_params)

    if action == "get_live_categories":
        cats = data if isinstance(data, list) else []
        return JSONResponse(local_cats + cats)

    elif action == "get_live_streams":
        cat_id = str(params.get("category_id", "")).strip()
        if cat_id in local_cat_ids:
            filt = "" if (cat_id == "99999" and "99999" not in cat_map.values()) else cat_id
            return JSONResponse(_build_local_xtream_streams(cat_map, cat_filter=filt))

        local_streams = _build_local_xtream_streams(cat_map)
        streams = _sanitize_xtream_payload(data) if isinstance(data, list) else []
        if not cat_id:
            return JSONResponse(local_streams + streams)
        return JSONResponse(streams)

    if data is not None:
        return JSONResponse(_sanitize_xtream_payload(data))
    return JSONResponse([])

async def _stream_local_hls_as_ts(slug: str, client_ip: str, username: Optional[str] = None):
    """Streams live HLS segments sequentially as continuous MPEG-TS for Xtream .ts requests."""
    clean_slug = StreamSupervisor.clean_slug(slug)
    stream_dir = os.path.join(STREAMS_DIR, clean_slug)
    index_path = os.path.join(stream_dir, "index.m3u8")

    async def ts_generator():
        ViewerTracker.acquire_stream_slot(clean_slug, client_ip, username=username)
        seen_segments = []
        idle_ticks = 0
        initialized = False
        try:
            while idle_ticks < 130:
                if not os.path.isfile(index_path):
                    idle_ticks += 1
                    await asyncio.sleep(0.35)
                    continue
                try:
                    with open(index_path, "r", encoding="utf-8", errors="ignore") as f:
                        raw_m3u8 = f.read()
                    lines = [ln.strip() for ln in raw_m3u8.splitlines() if ln.strip() and not ln.strip().startswith("#")]
                    # If master playlist (ABR), always select highest resolution/bitrate variant
                    if "#EXT-X-STREAM-INF" in raw_m3u8 or (lines and lines[0].endswith(".m3u8")):
                        master_pick = StreamSupervisor._parse_hls_master_playlist(raw_m3u8, "", policy="highest")
                        best_var = master_pick.get("chosen_uri") or (lines[0] if lines else "")
                        var_path = os.path.join(stream_dir, os.path.basename(best_var))
                        if os.path.isfile(var_path):
                            with open(var_path, "r", encoding="utf-8", errors="ignore") as vf:
                                lines = [ln.strip() for ln in vf if ln.strip() and not ln.strip().startswith("#")]

                    if not initialized and len(lines) > 2:
                        # Start near live edge (last 2 segments)
                        lines_to_send = lines[-2:]
                        seen_segments.extend(lines[:-2])
                    else:
                        lines_to_send = [seg for seg in lines if seg not in seen_segments]
                    initialized = True

                    if lines_to_send:
                        idle_ticks = 0
                        ViewerTracker.record_activity(clean_slug, client_ip, username=username)
                        for seg in lines_to_send:
                            seen_segments.append(seg)
                            if len(seen_segments) > 100:
                                seen_segments = seen_segments[-50:]
                            seg_file = os.path.join(stream_dir, os.path.basename(seg))
                            if os.path.isfile(seg_file):
                                with open(seg_file, "rb") as sf:
                                    while True:
                                        chunk = sf.read(16384)
                                        if not chunk:
                                            break
                                        yield chunk
                    else:
                        idle_ticks += 1
                except Exception:
                    idle_ticks += 1
                await asyncio.sleep(0.35)
        finally:
            ViewerTracker.release_stream_slot(client_ip, username=username)

    return StreamingResponse(
        ts_generator(),
        media_type="video/mp2t",
        headers={
            "Access-Control-Allow-Origin": "*",
            "Access-Control-Allow-Methods": "GET, HEAD, OPTIONS",
            "Access-Control-Allow-Headers": "*",
            "Cache-Control": "no-cache",
            "X-Accel-Buffering": "no",
            "Connection": "close"
        }
    )

async def _authenticate_xtream_stream_request(request: Request):
    client_ip = get_client_ip(request)
    rate_key = f"xtream_stream:{client_ip}"
    if RateLimiter.is_blocked(rate_key, max_attempts=20, window=60):
        return None, client_ip, Response("Too many failed requests", status_code=429)

    username = request.path_params.get("username", "").strip()
    password = request.path_params.get("password", "").strip()
    authed_user = XtreamProxyManager.resolve_user(username, password)
    if not authed_user:
        RateLimiter.record_failure(rate_key, window=60)
        return None, client_ip, Response("Unauthorized", status_code=401)
    RateLimiter.reset(rate_key)

    if not ViewerTracker.is_user_connection_allowed(authed_user["username"], client_ip, authed_user.get("max_connections", 0)):
        return None, client_ip, Response("Maximum concurrent connections reached", status_code=429)

    return authed_user, client_ip, None

async def serve_xtream_live_stream(request: Request):
    if request.method in ("OPTIONS", "HEAD"):
        spec_q = request.path_params.get("stream_spec", "").strip().lower()
        ct = "application/vnd.apple.mpegurl" if spec_q.endswith(".m3u8") else "video/mp2t"
        return Response("", status_code=200, headers={
            "Access-Control-Allow-Origin": "*",
            "Access-Control-Allow-Methods": "GET, HEAD, OPTIONS",
            "Access-Control-Allow-Headers": "*",
            "Content-Type": ct
        })

    authed_user, client_ip, err_resp = await _authenticate_xtream_stream_request(request)
    if err_resp is not None:
        return err_resp

    stream_spec = request.path_params.get("stream_spec", "").strip()
    request.state.xtream_user = authed_user

    target = stream_spec
    if target.endswith(".m3u8"):
        target = target[:-5]
    elif target.endswith(".ts"):
        target = target[:-3]

    channels = JsonDB.get_channels()
    for ch in channels:
        if str(ch.get("id")) == target or ch.get("slug") == target or ch.get("slug") == stream_spec:
            slug = ch.get("slug", "")
            clean_slug = StreamSupervisor.clean_slug(slug)
            if stream_spec.endswith(".m3u8") or target == stream_spec:
                request.path_params["slug"] = slug
                request.path_params["filename"] = "index.m3u8"
                u_enc = urllib.parse.quote(request.path_params.get("username", "").strip(), safe="")
                p_enc = urllib.parse.quote(request.path_params.get("password", "").strip(), safe="")
                request.state.hls_path_prefix = f"/live/{u_enc}/{p_enc}/{clean_slug}"
                return await serve_live_stream(request)
            seg_candidate = os.path.join(STREAMS_DIR, clean_slug, os.path.basename(stream_spec))
            if os.path.isfile(seg_candidate):
                request.path_params["slug"] = slug
                request.path_params["filename"] = os.path.basename(stream_spec)
                return await serve_live_stream(request)
            return await _stream_local_hls_as_ts(slug, client_ip, username=authed_user["username"])

    return await XtreamProxyManager.get_stream_response(
        "live",
        stream_spec,
        username=authed_user["username"],
        client_ip=client_ip,
        client_password=request.path_params.get("password", "").strip(),
    )

async def serve_xtream_hls_proxy(request: Request):
    if request.method in ("OPTIONS", "HEAD"):
        return Response("", status_code=200, headers={
            "Access-Control-Allow-Origin": "*",
            "Access-Control-Allow-Methods": "GET, HEAD, OPTIONS",
            "Access-Control-Allow-Headers": "*",
        })
    authed_user, client_ip, err_resp = await _authenticate_xtream_stream_request(request)
    if err_resp is not None:
        return err_resp

    target_url = request.query_params.get("u", "").strip()
    sig = request.query_params.get("sig", "").strip()
    username = authed_user["username"]
    client_password = request.path_params.get("password", "").strip()

    if not _verify_xtream_hls_url(username, target_url, sig) or not is_safe_remote_http_url(target_url):
        return Response("Forbidden", status_code=403)

    cfg = XtreamProxyManager.get_config()
    req_headers = {"User-Agent": cfg["user_agent"], "Accept": "*/*"}
    client = XtreamProxyManager.get_client()
    resp_headers = {
        "Access-Control-Allow-Origin": "*",
        "Access-Control-Allow-Methods": "GET, HEAD, OPTIONS",
        "Access-Control-Allow-Headers": "*",
        "Cache-Control": "no-cache",
    }

    try:
        cur_url = target_url
        resp = None
        for _ in range(5):
            req = client.build_request("GET", cur_url, headers=req_headers)
            resp = await client.send(req, stream=True, follow_redirects=False)
            if resp.status_code in (301, 302, 303, 307, 308):
                loc = (resp.headers.get("location") or "").strip()
                await resp.aclose()
                resp = None
                if not loc:
                    return Response("Upstream redirect missing location", status_code=502)
                next_url = urllib.parse.urljoin(cur_url, loc)
                if not is_safe_remote_http_url(next_url):
                    return Response("Forbidden redirect target", status_code=403)
                cur_url = next_url
                continue
            break
        if resp is None:
            return Response("Too many upstream redirects", status_code=502)
    except Exception as e:
        return Response(f"Upstream HLS error: {e}", status_code=502)

    if resp.status_code >= 400:
        status = resp.status_code
        await resp.aclose()
        return Response(f"Upstream error ({status})", status_code=502)

    ctype = (resp.headers.get("content-type") or "").lower()
    url_path = urllib.parse.urlparse(str(resp.url)).path.lower()
    is_playlist = ("mpegurl" in ctype) or url_path.endswith(".m3u8")

    if is_playlist:
        try:
            body_bytes = await resp.aread()
            final_url = str(resp.url)
        finally:
            await resp.aclose()
        if client_ip:
            ViewerTracker.record_activity("xp_hls_proxy", client_ip, username=username)
        rewritten = _rewrite_upstream_m3u8(body_bytes.decode("utf-8", errors="replace"), final_url, username, client_password)
        return Response(rewritten, status_code=200, media_type="application/vnd.apple.mpegurl", headers=resp_headers)

    media_type = resp.headers.get("content-type") or ("application/octet-stream" if url_path.endswith(".key") else "video/mp2t")

    async def seg_stream():
        try:
            if client_ip:
                ViewerTracker.record_activity("xp_hls_proxy", client_ip, username=username)
            async for chunk in resp.aiter_bytes(chunk_size=65536):
                if chunk:
                    yield chunk
        finally:
            await resp.aclose()

    return StreamingResponse(seg_stream(), media_type=media_type, headers=resp_headers)

async def serve_xtream_live_segment(request: Request):
    if request.method in ("OPTIONS", "HEAD"):
        return Response("", status_code=200, headers={
            "Access-Control-Allow-Origin": "*",
            "Access-Control-Allow-Methods": "GET, HEAD, OPTIONS",
            "Access-Control-Allow-Headers": "*",
        })
    authed_user, _, err_resp = await _authenticate_xtream_stream_request(request)
    if err_resp is not None:
        return err_resp
    request.state.xtream_user = authed_user
    filename = os.path.basename(request.path_params.get("filename", ""))
    if filename == "drm.key":
        return await serve_live_drm_key(request)
    if filename.endswith(".m3u8"):
        u_enc = urllib.parse.quote(request.path_params.get("username", "").strip(), safe="")
        p_enc = urllib.parse.quote(request.path_params.get("password", "").strip(), safe="")
        clean_slug = StreamSupervisor.clean_slug(request.path_params.get("slug", ""))
        request.state.hls_path_prefix = f"/live/{u_enc}/{p_enc}/{clean_slug}"
    return await serve_live_stream(request)

async def serve_xtream_movie_stream(request: Request):
    if request.method in ("OPTIONS", "HEAD"):
        return Response("", status_code=200, headers={"Access-Control-Allow-Origin": "*"})
    authed_user, client_ip, err_resp = await _authenticate_xtream_stream_request(request)
    if err_resp is not None:
        return err_resp
    stream_spec = request.path_params.get("stream_spec", "").strip()
    return await XtreamProxyManager.get_stream_response(
        "movie",
        stream_spec,
        username=authed_user["username"],
        client_ip=client_ip,
        range_header=request.headers.get("range"),
    )

async def serve_xtream_series_stream(request: Request):
    if request.method in ("OPTIONS", "HEAD"):
        return Response("", status_code=200, headers={"Access-Control-Allow-Origin": "*"})
    authed_user, client_ip, err_resp = await _authenticate_xtream_stream_request(request)
    if err_resp is not None:
        return err_resp
    stream_spec = request.path_params.get("stream_spec", "").strip()
    return await XtreamProxyManager.get_stream_response(
        "series",
        stream_spec,
        username=authed_user["username"],
        client_ip=client_ip,
        range_header=request.headers.get("range"),
    )

async def api_xtream_proxy_config_get(request: Request):
    user = get_current_user(request)
    if not user or user.get("role") != "admin":
        return JSONResponse({"detail": "Unauthorized"}, status_code=401)

    cfg = XtreamProxyManager.get_config()
    base_url = get_base_url(request)
    c_user = cfg.get("client_user", "user1")
    c_pass = cfg.get("client_pass", "123456")

    return JSONResponse({
        "enabled": cfg["enabled"],
        "upstream_host": cfg["host"],
        "upstream_user": cfg["username"],
        "upstream_pass": cfg["password"],
        "upstream_ua": cfg["user_agent"],
        "client_user": c_user,
        "client_pass": c_pass,
        "client_max_connections": cfg.get("client_max_connections", 0),
        "client_exp_date": cfg.get("client_exp_date", ""),
        "shared_relay": cfg.get("shared_relay", True),
        "buffer_kb": cfg.get("buffer_kb", 512),
        "active_connections": ViewerTracker.get_user_active_count(c_user),
        "active_relays": len(XtreamProxyManager._relays),
        "base_url": base_url,
        "m3u_url": f"{base_url}/get.php?username={urllib.parse.quote(c_user)}&password={urllib.parse.quote(c_pass)}&type=m3u_plus",
        "player_api_url": f"{base_url}/player_api.php?username={urllib.parse.quote(c_user)}&password={urllib.parse.quote(c_pass)}"
    })

async def api_xtream_proxy_config_save(request: Request):
    user = get_current_user(request)
    if not user or user.get("role") != "admin":
        return JSONResponse({"detail": "Unauthorized"}, status_code=401)

    body = await parse_json_body(request)
    if body is None:
        return JSONResponse({"detail": "Invalid JSON"}, status_code=400)

    enabled = "1" if body.get("enabled", True) else "0"
    host = str(body.get("upstream_host", "")).strip().rstrip("/")
    if host and not is_safe_remote_http_url(host):
        return JSONResponse({"detail": "عنوان السيرفر المزود غير صالح"}, status_code=400)

    u = str(body.get("upstream_user", "")).strip()
    p = str(body.get("upstream_pass", "")).strip()
    ua = sanitize_http_header_value(body.get("upstream_ua", "VLC/3.0.18 LibVLC/3.0.18")) or "VLC/3.0.18 LibVLC/3.0.18"
    c_user = str(body.get("client_user", "user1")).strip() or "user1"
    c_pass = str(body.get("client_pass", "123456")).strip() or "123456"

    try:
        max_conns = max(0, int(body.get("client_max_connections", 0) or 0))
    except Exception:
        max_conns = 0
    client_exp_date = str(body.get("client_exp_date", "") or "").strip()[:10]
    shared_relay = "1" if body.get("shared_relay", True) else "0"
    try:
        buffer_kb = max(64, min(8192, int(body.get("buffer_kb", 1536) or 1536)))
    except Exception:
        buffer_kb = 1536

    JsonDB.set_setting("xtream_proxy_enabled", enabled)
    JsonDB.set_setting("xtream_upstream_host", host)
    JsonDB.set_setting("xtream_upstream_user", u)
    JsonDB.set_setting("xtream_upstream_pass", p)
    JsonDB.set_setting("xtream_upstream_ua", ua)
    JsonDB.set_setting("xtream_client_user", c_user)
    JsonDB.set_setting("xtream_client_pass", c_pass)
    JsonDB.set_setting("xtream_client_max_connections", str(max_conns))
    JsonDB.set_setting("xtream_client_exp_date", client_exp_date)
    JsonDB.set_setting("xtream_shared_relay", shared_relay)
    JsonDB.set_setting("xtream_buffer_kb", str(buffer_kb))

    XtreamProxyManager.clear_cache()
    await XtreamProxyManager.stop_all_relays()
    return JSONResponse({"status": "success", "message": "تم حفظ إعدادات خادم الإكستريم وتحديث بيانات المشتركين بنجاح"})

async def api_xtream_proxy_warm_cache(request: Request):
    user = get_current_user(request)
    if not user or user.get("role") != "admin":
        return JSONResponse({"detail": "Unauthorized"}, status_code=401)

    cfg = XtreamProxyManager.get_config()
    if not cfg["enabled"] or not cfg["host"] or not cfg["username"] or not cfg["password"]:
        return JSONResponse({"success": False, "detail": "خادم الإكستريم غير مفعل أو البيانات غير مكتملة"}, status_code=400)

    try:
        actions = [
            "get_live_categories",
            "get_vod_categories",
            "get_series_categories",
            "get_live_streams",
            "get_vod_streams",
            "get_series"
        ]
        tasks = [XtreamProxyManager.query_upstream_api(act, force_refresh=True) for act in actions]
        results = await asyncio.gather(*tasks, return_exceptions=True)

        live_cnt = len(results[3]) if isinstance(results[3], list) else 0
        vod_cnt = len(results[4]) if isinstance(results[4], list) else 0
        ser_cnt = len(results[5]) if isinstance(results[5], list) else 0

        return JSONResponse({
            "success": True,
            "live_count": live_cnt,
            "vod_count": vod_cnt,
            "series_count": ser_cnt,
            "message": f"تم التخزين المسبق بنجاح: {live_cnt} قناة، {vod_cnt} فيلم، {ser_cnt} مسلسل في الذاكرة لتشغيل فوري!"
        })
    except Exception as e:
        return JSONResponse({"success": False, "detail": f"فشل التخزين المسبق: {str(e)}"}, status_code=400)

async def api_xtream_proxy_test(request: Request):
    user = get_current_user(request)
    if not user or user.get("role") != "admin":
        return JSONResponse({"detail": "Unauthorized"}, status_code=401)

    body = await parse_json_body(request)
    if body is None:
        return JSONResponse({"detail": "Invalid JSON"}, status_code=400)

    host = str(body.get("upstream_host", "")).strip().rstrip("/")
    u = str(body.get("upstream_user", "")).strip()
    p = str(body.get("upstream_pass", "")).strip()
    ua = sanitize_http_header_value(body.get("upstream_ua", "VLC/3.0.18 LibVLC/3.0.18")) or "VLC/3.0.18 LibVLC/3.0.18"

    if not host or not u or not p:
        return JSONResponse({"success": False, "detail": "بيانات السيرفر غير مكتملة"}, status_code=400)
    if not is_safe_remote_http_url(host):
        return JSONResponse({"success": False, "detail": "عنوان السيرفر المزود غير صالح"}, status_code=400)

    try:
        url = f"{host}/player_api.php?username={urllib.parse.quote(u)}&password={urllib.parse.quote(p)}"
        client = XtreamProxyManager.get_client()
        r = await client.get(url, headers={"User-Agent": ua}, timeout=10.0)
        if r.status_code == 200:
            data = r.json()
            u_info = data.get("user_info", {})
            auth = u_info.get("auth")
            if auth == 1:
                cats_r = await client.get(f"{url}&action=get_live_categories", headers={"User-Agent": ua}, timeout=10.0)
                cat_cnt = len(cats_r.json()) if cats_r.status_code == 200 and isinstance(cats_r.json(), list) else 0
                return JSONResponse({
                    "success": True,
                    "status": u_info.get("status", "Active"),
                    "exp_date": u_info.get("exp_date", ""),
                    "max_connections": u_info.get("max_connections", "1"),
                    "categories_count": cat_cnt,
                    "message": "تم الاتصال بسيرفر الإكستريم بنجاح وتأكيد الحساب!"
                })
            else:
                return JSONResponse({"success": False, "detail": "بيانات الدخول غير صحيحة أو الحساب غير نشط لدى المزود"}, status_code=400)
        else:
            return JSONResponse({"success": False, "detail": f"استجاب السيرفر برمز خطأ {r.status_code}"}, status_code=400)
    except Exception as e:
        return JSONResponse({"success": False, "detail": f"فشل الاتصال بالسيرفر: {str(e)}"}, status_code=400)

async def api_monitor_overview(request: Request):
    user = get_current_user(request)
    if not user or user.get("role") != "admin":
        return JSONResponse({"detail": "Unauthorized"}, status_code=401)

    sessions_map = ViewerTracker.get_active_user_sessions()
    sessions = []
    for uname, entries in sessions_map.items():
        for item in entries:
            sessions.append({
                "username": uname,
                "ip": item.get("ip", ""),
                "slug": item.get("slug", ""),
                "streams": int(item.get("streams", 0) or 0),
            })

    relays = []
    for rkey, relay in list(XtreamProxyManager._relays.items()):
        if relay.stop_event.is_set():
            continue
        parts = rkey.split("|")
        relays.append({
            "key": rkey,
            "stream_spec": parts[-1] if parts else rkey,
            "subscribers": len(relay.subscribers),
            "buffer_kb": round((relay.ring_bytes or 0) / 1024, 1),
        })

    channels_by_id = {c["id"]: c for c in JsonDB.get_channels()}
    now = time.time()
    ffmpeg_streams = []
    with StreamSupervisor._lock:
        for cid, proc in list(StreamSupervisor._processes.items()):
            if proc.poll() is not None:
                continue
            ch = channels_by_id.get(cid, {})
            slug = ch.get("slug", "")
            started_at = StreamSupervisor._started_at.get(cid, now)
            ffmpeg_streams.append({
                "channel_id": cid,
                "name": ch.get("name", f"Channel {cid}"),
                "slug": slug,
                "pid": proc.pid,
                "uptime_sec": max(0, int(now - started_at)),
                "using_fallback": bool(StreamSupervisor._using_fallback.get(cid, False)),
                "viewers": ViewerTracker.get_channel_viewers(slug) if slug else 0,
            })

    return JSONResponse({
        "sessions": sessions,
        "relays": relays,
        "ffmpeg_streams": ffmpeg_streams,
        "total_viewers": ViewerTracker.get_total_viewers(),
        "unique_ips": ViewerTracker.get_unique_ips_count(),
    })

async def api_monitor_kick(request: Request):
    user = get_current_user(request)
    if not user or user.get("role") != "admin":
        return JSONResponse({"detail": "Unauthorized"}, status_code=401)
    body = await parse_json_body(request)
    if not body:
        return JSONResponse({"detail": "Invalid JSON"}, status_code=400)
    uname = str(body.get("username", "")).strip()
    ip = str(body.get("ip", "")).strip()
    if not ip:
        return JSONResponse({"detail": "IP required"}, status_code=400)
    kicked = ViewerTracker.kick_session(uname, ip)
    return JSONResponse({"status": "ok", "kicked": kicked})

async def api_monitor_stop_relay(request: Request):
    user = get_current_user(request)
    if not user or user.get("role") != "admin":
        return JSONResponse({"detail": "Unauthorized"}, status_code=401)
    body = await parse_json_body(request)
    if not body:
        return JSONResponse({"detail": "Invalid JSON"}, status_code=400)
    key = str(body.get("key", "")).strip()
    relay = XtreamProxyManager._relays.get(key)
    if relay is not None:
        await relay.close()
        return JSONResponse({"status": "stopped"})
    return JSONResponse({"detail": "Relay not found"}, status_code=404)

async def api_logs_audit(request: Request):
    user = get_current_user(request)
    if not user or user.get("role") != "admin":
        return JSONResponse({"detail": "Unauthorized"}, status_code=401)
    level = request.query_params.get("level", "").strip().upper()
    q = request.query_params.get("q", "").strip().lower()
    with JsonDB._lock:
        raw_logs = [dict(l) for l in JsonDB._data.get("stream_logs", [])]
    raw_logs.reverse()
    filtered = []
    for entry in raw_logs:
        if level and str(entry.get("level", "")).upper() != level:
            continue
        if q:
            hay = f"{entry.get('slug', '')} {entry.get('message', '')} {entry.get('level', '')}".lower()
            if q not in hay:
                continue
        filtered.append(entry)
        if len(filtered) >= 120:
            break
    blocks = RateLimiter.get_active_blocks(window=60, min_attempts=3)
    return JSONResponse({"logs": filtered, "blocked": blocks})

async def api_logs_unblock(request: Request):
    user = get_current_user(request)
    if not user or user.get("role") != "admin":
        return JSONResponse({"detail": "Unauthorized"}, status_code=401)
    body = await parse_json_body(request)
    if not body:
        return JSONResponse({"detail": "Invalid JSON"}, status_code=400)
    key = str(body.get("key", "")).strip()
    if not key:
        return JSONResponse({"detail": "Key required"}, status_code=400)
    RateLimiter.reset(key)
    return JSONResponse({"status": "ok"})

async def api_xtream_proxy_refresh_cache(request: Request):
    user = get_current_user(request)
    if not user or user.get("role") != "admin":
        return JSONResponse({"detail": "Unauthorized"}, status_code=401)

    XtreamProxyManager.clear_cache()
    return JSONResponse({"status": "success", "message": "تم إفراغ الذاكرة المؤقتة وتحديث البيانات"})

# ==============================================================================
# 12.5 P2P HLS DISTRIBUTION TRACKER, CONFIG, TELEMETRY & COMPATIBLE PLAYER
# ==============================================================================

def _get_ws_base_url(request: Request) -> str:
    base = get_base_url(request)
    if base.startswith("https://"):
        return "wss://" + base[8:]
    if base.startswith("http://"):
        return "ws://" + base[7:]
    return "ws://" + base

async def ws_p2p_tracker(websocket: WebSocket):
    """
    Built-in WebTorrent-compatible WebSocket Signaling Tracker for P2P HLS peers.
    Enforces stream token validation when require_stream_token is enabled and isolates
    peers strictly by (info_hash / swarm_id).
    """
    token = (websocket.query_params.get("token") or "").strip()
    slug_hint = StreamSupervisor.clean_slug(websocket.query_params.get("slug") or "")
    quality_hint = (websocket.query_params.get("quality") or "default").strip()[:32]

    if JsonDB.get_setting("require_stream_token", "0").strip() == "1":
        authed = JsonDB.get_user_by_token(token) if token else None
        if not authed:
            cookie_tok = websocket.cookies.get("iptv_session")
            authed = verify_session_token(cookie_tok)
        if not authed:
            await websocket.close(code=4403)
            return

    await websocket.accept()
    try:
        while True:
            raw_msg = await websocket.receive_text()
            try:
                msg = json.loads(raw_msg)
            except Exception:
                continue
            if not isinstance(msg, dict):
                continue

            action = msg.get("action")
            if action != "announce":
                continue

            info_hash = str(msg.get("info_hash") or "").strip()[:128]
            peer_id = str(msg.get("peer_id") or "").strip()[:128]
            if not info_hash or not peer_id:
                continue

            P2PManager.register_peer(info_hash, peer_id, websocket, slug=slug_hint, quality=quality_hint)

            # Handle WebRTC SDP answer relay
            to_peer_id = str(msg.get("to_peer_id") or "").strip()
            answer = msg.get("answer")
            offer_id = msg.get("offer_id")
            if to_peer_id and answer is not None:
                target_ws = P2PManager.get_peer_ws(info_hash, to_peer_id)
                if target_ws is not None:
                    try:
                        await target_ws.send_text(json.dumps({
                            "action": "announce",
                            "info_hash": info_hash,
                            "peer_id": peer_id,
                            "answer": answer,
                            "offer_id": offer_id,
                        }))
                    except Exception:
                        pass
                continue

            # Handle WebRTC SDP offers relay to peers in the same swarm
            offers = msg.get("offers")
            if isinstance(offers, list) and offers:
                numwant = min(len(offers), max(1, min(20, int(msg.get("numwant", 10) or 10))))
                targets = P2PManager.get_swarm_targets(info_hash, peer_id, limit=numwant)
                for idx, (target_pid, target_ws) in enumerate(targets):
                    if idx >= len(offers):
                        break
                    offer_item = offers[idx]
                    if not isinstance(offer_item, dict):
                        continue
                    try:
                        await target_ws.send_text(json.dumps({
                            "action": "announce",
                            "info_hash": info_hash,
                            "peer_id": peer_id,
                            "offer": offer_item.get("offer"),
                            "offer_id": offer_item.get("offer_id"),
                        }))
                    except Exception:
                        pass

            swarm_count = P2PManager.get_swarm_counts(info_hash)
            try:
                await websocket.send_text(json.dumps({
                    "action": "announce",
                    "interval": 15,
                    "info_hash": info_hash,
                    "complete": max(0, swarm_count - 1),
                    "incomplete": 1,
                }))
            except Exception:
                break
    except WebSocketDisconnect:
        pass
    except Exception:
        pass
    finally:
        P2PManager.unregister_ws(websocket)

async def api_p2p_channel_config(request: Request):
    """Returns P2P configuration for a channel without exposing source URLs."""
    if request.method == "OPTIONS":
        return Response("", status_code=200, headers={
            "Access-Control-Allow-Origin": "*",
            "Access-Control-Allow-Methods": "GET, OPTIONS",
            "Access-Control-Allow-Headers": "*",
        })
    clean_slug = StreamSupervisor.clean_slug(request.path_params.get("slug", ""))
    if not clean_slug:
        return JSONResponse({"detail": "Channel not found"}, status_code=404)

    _, ch, token, drm_key_param, client_ip, err_resp = await _authorize_live_request(request, clean_slug)
    if err_resp is not None:
        return err_resp
    if not ch:
        return JSONResponse({"detail": "Channel not found"}, status_code=404)

    ws_base = _get_ws_base_url(request)
    http_base = get_base_url(request)
    stream_url = f"{http_base}/live/{urllib.parse.quote(clean_slug)}/index.m3u8"
    qp = []
    if token:
        qp.append(f"token={urllib.parse.quote(token)}")
    if drm_key_param:
        qp.append(f"key={urllib.parse.quote(drm_key_param)}")
    if qp:
        stream_url += "?" + "&".join(qp)

    cfg = P2PManager.get_channel_p2p_config(ch, ws_base, client_ip=client_ip, token=token)
    cfg["stream_url"] = stream_url
    cfg["channel_name"] = ch.get("name", clean_slug)
    cfg["transcode_mode"] = ch.get("transcode_mode", "copy")
    return JSONResponse(cfg)

async def api_p2p_telemetry(request: Request):
    """Receives real P2P vs HTTP transfer telemetry from compatible players."""
    if request.method == "OPTIONS":
        return Response("", status_code=200, headers={
            "Access-Control-Allow-Origin": "*",
            "Access-Control-Allow-Methods": "POST, OPTIONS",
            "Access-Control-Allow-Headers": "*",
        })
    body = await parse_json_body(request)
    if not body:
        return JSONResponse({"detail": "Invalid JSON"}, status_code=400)

    clean_slug = StreamSupervisor.clean_slug(str(body.get("slug", "")))
    if not clean_slug:
        return JSONResponse({"detail": "Invalid slug"}, status_code=400)

    if JsonDB.get_setting("require_stream_token", "0").strip() == "1":
        tok = str(body.get("token") or request.query_params.get("token") or "").strip()
        authed = JsonDB.get_user_by_token(tok) if tok else get_current_user(request)
        if not authed:
            return JSONResponse({"detail": "Unauthorized"}, status_code=403)

    P2PManager.record_client_telemetry(
        slug=clean_slug,
        quality=str(body.get("quality", "default") or "default")[:32],
        p2p_bytes=body.get("p2p_bytes", 0),
        client_http_bytes=body.get("http_bytes", 0),
        fallbacks=body.get("fallbacks", 0),
        p2p_errors=body.get("p2p_errors", 0),
        segment_errors=body.get("segment_errors", 0),
        error_detail=str(body.get("error_detail", "") or "")[:200],
    )
    return JSONResponse({"status": "ok"})

async def api_p2p_stats(request: Request):
    user = get_current_user(request)
    if not user or user.get("role") != "admin":
        return JSONResponse({"detail": "Unauthorized"}, status_code=401)

    period = request.query_params.get("period", "24h").strip().lower()
    if period not in P2PManager.PERIOD_SECONDS:
        period = "24h"
    slug_filter = StreamSupervisor.clean_slug(request.query_params.get("slug", ""))
    quality_filter = request.query_params.get("quality", "").strip()

    stats = P2PManager.get_stats(period=period, slug_filter=slug_filter, quality_filter=quality_filter)
    channels = JsonDB.get_channels()
    stats["channels"] = [
        {
            "id": c["id"],
            "name": c.get("name", ""),
            "slug": c.get("slug", ""),
            "status": c.get("status", "offline"),
            "transcode_mode": c.get("transcode_mode", "copy"),
            "p2p_enabled": int(c.get("p2p_enabled", 1) if c.get("p2p_enabled") is not None else 1),
            "p2p_priority_percent": c.get("p2p_priority_percent"),
            "p2p_peer_timeout_ms": c.get("p2p_peer_timeout_ms"),
            "p2p_max_peers": c.get("p2p_max_peers"),
            "p2p_cache_mb": c.get("p2p_cache_mb"),
            "p2p_rollout_percent": c.get("p2p_rollout_percent"),
        }
        for c in channels
    ]
    return JSONResponse(stats)

async def api_p2p_settings_update(request: Request):
    user = get_current_user(request)
    if not user or user.get("role") != "admin":
        return JSONResponse({"detail": "Unauthorized"}, status_code=401)

    body = await parse_json_body(request)
    if body is None:
        return JSONResponse({"detail": "Invalid JSON"}, status_code=400)

    def _clamp(val, lo, hi, default):
        try:
            return str(max(lo, min(hi, int(val))))
        except Exception:
            return str(default)

    if "p2p_enabled" in body:
        JsonDB.set_setting("p2p_enabled", "1" if str(body["p2p_enabled"]).lower() in ("1", "true", "yes", "on") else "0")
    if "p2p_priority_percent" in body:
        JsonDB.set_setting("p2p_priority_percent", _clamp(body["p2p_priority_percent"], 0, 100, 85))
    if "p2p_peer_timeout_ms" in body:
        JsonDB.set_setting("p2p_peer_timeout_ms", _clamp(body["p2p_peer_timeout_ms"], 500, 30000, 3500))
    if "p2p_max_peers" in body:
        JsonDB.set_setting("p2p_max_peers", _clamp(body["p2p_max_peers"], 1, 100, 20))
    if "p2p_cache_mb" in body:
        JsonDB.set_setting("p2p_cache_mb", _clamp(body["p2p_cache_mb"], 10, 1024, 100))
    if "p2p_cache_ttl_sec" in body:
        JsonDB.set_setting("p2p_cache_ttl_sec", _clamp(body["p2p_cache_ttl_sec"], 10, 3600, 120))
    if "p2p_rollout_percent" in body:
        JsonDB.set_setting("p2p_rollout_percent", _clamp(body["p2p_rollout_percent"], 0, 100, 100))
    if "p2p_trackers" in body:
        JsonDB.set_setting("p2p_trackers", str(body["p2p_trackers"] or "").strip())
    if "p2p_stun_servers" in body:
        JsonDB.set_setting("p2p_stun_servers", str(body["p2p_stun_servers"] or "").strip())
    if "p2p_turn_url" in body:
        JsonDB.set_setting("p2p_turn_url", str(body["p2p_turn_url"] or "").strip())
    if "p2p_turn_user" in body:
        JsonDB.set_setting("p2p_turn_user", str(body["p2p_turn_user"] or "").strip())
    if "p2p_turn_pass" in body:
        JsonDB.set_setting("p2p_turn_pass", str(body["p2p_turn_pass"] or "").strip())

    return JSONResponse({"status": "updated", "settings": P2PManager.get_global_settings()})

async def api_p2p_channel_toggle(request: Request):
    user = get_current_user(request)
    if not user or user.get("role") != "admin":
        return JSONResponse({"detail": "Unauthorized"}, status_code=401)

    cid = int(request.path_params["id"])
    ch = JsonDB.get_channel(cid)
    if not ch:
        return JSONResponse({"detail": "Channel not found"}, status_code=404)

    body = await parse_json_body(request) or {}
    if "p2p_enabled" in body:
        new_val = 1 if str(body["p2p_enabled"]).lower() in ("1", "true", "yes", "on") else 0
    else:
        cur = int(ch.get("p2p_enabled", 1) if ch.get("p2p_enabled") is not None else 1)
        new_val = 0 if cur else 1

    updates = {"p2p_enabled": new_val}
    for opt_k in ("p2p_priority_percent", "p2p_peer_timeout_ms", "p2p_max_peers", "p2p_cache_mb", "p2p_rollout_percent"):
        if opt_k in body:
            updates[opt_k] = _opt_int(body[opt_k])
    JsonDB.update_channel(cid, updates)
    return JSONResponse({"status": "ok", "p2p_enabled": new_val})

async def serve_p2p_player_page(request: Request):
    """
    Compatible P2P HLS Web Player for custom apps / WebViews / browsers.
    Plays the exact same /live/{slug}/index.m3u8 endpoint with HlsJsP2PEngine + automatic HTTP fallback.
    """
    clean_slug = StreamSupervisor.clean_slug(request.path_params.get("slug", ""))
    if not clean_slug:
        return Response("Stream not found", status_code=404)

    _, ch, token, drm_key_param, client_ip, err_resp = await _authorize_live_request(request, clean_slug)
    if err_resp is not None:
        return err_resp
    if not ch:
        return Response("Channel not found", status_code=404)

    ws_base = _get_ws_base_url(request)
    cfg = P2PManager.get_channel_p2p_config(ch, ws_base, client_ip=client_ip, token=token)
    qp = []
    if token:
        qp.append(f"token={urllib.parse.quote(token)}")
    if drm_key_param:
        qp.append(f"key={urllib.parse.quote(drm_key_param)}")
    qs_str = ("?" + "&".join(qp)) if qp else ""
    stream_url = f"/live/{urllib.parse.quote(clean_slug)}/index.m3u8{qs_str}"

    cfg_json = json.dumps({
        "slug": clean_slug,
        "name": ch.get("name", clean_slug),
        "streamUrl": stream_url,
        "token": token,
        "p2p": cfg,
    }, ensure_ascii=False)

    html = f"""<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>{ch.get("name", clean_slug)} - P2P Player</title>
<script src="https://cdn.jsdelivr.net/npm/hls.js@~1/dist/hls.min.js"></script>
<script type="importmap">
{{
  "imports": {{
    "p2p-media-loader-core": "https://cdn.jsdelivr.net/npm/p2p-media-loader-core@^4/dist/p2p-media-loader-core.es.min.js",
    "p2p-media-loader-hlsjs": "https://cdn.jsdelivr.net/npm/p2p-media-loader-hlsjs@^4/dist/p2p-media-loader-hlsjs.es.min.js"
  }}
}}
</script>
<style>
  body {{ margin: 0; background: #020617; color: #e2e8f0; font-family: system-ui, sans-serif; display: flex; flex-direction: column; height: 100vh; }}
  .hud {{ display: flex; flex-wrap: wrap; gap: 10px; align-items: center; justify-content: space-between; padding: 8px 14px; background: #0f172a; border-bottom: 1px solid #1e293b; font-size: 12px; }}
  .badge {{ padding: 3px 8px; border-radius: 6px; font-weight: 700; }}
  .p2p-on {{ background: #064e3b; color: #34d399; }}
  .p2p-off {{ background: #334155; color: #cbd5e1; }}
  video {{ width: 100%; flex: 1; background: #000; object-fit: contain; }}
</style>
</head>
<body>
<div class="hud">
  <div><strong id="ch-title"></strong></div>
  <div style="display:flex;gap:8px;flex-wrap:wrap;align-items:center;">
    <span id="p2p-mode" class="badge p2p-off">HTTP</span>
    <span>Peers: <strong id="m-peers">0</strong></span>
    <span>P2P: <strong id="m-p2p">0 KB</strong></span>
    <span>HTTP: <strong id="m-http">0 KB</strong></span>
    <span>Saved: <strong id="m-saved">0%</strong></span>
  </div>
</div>
<video id="video" controls autoplay playsinline></video>
<script type="module">
const CFG = {cfg_json};
document.getElementById('ch-title').textContent = CFG.name;
const video = document.getElementById('video');
const modeBadge = document.getElementById('p2p-mode');

let pendingP2P = 0, pendingHTTP = 0, pendingFB = 0, pendingPE = 0, pendingSE = 0;
let totalP2P = 0, totalHTTP = 0;
const peerIds = new Set();
let curQuality = "default";

function fmtBytes(b) {{
  if (b >= 1048576) return (b / 1048576).toFixed(2) + " MB";
  return (b / 1024).toFixed(1) + " KB";
}}
function renderHud() {{
  document.getElementById('m-peers').textContent = String(peerIds.size);
  document.getElementById('m-p2p').textContent = fmtBytes(totalP2P);
  document.getElementById('m-http').textContent = fmtBytes(totalHTTP);
  const tot = totalP2P + totalHTTP;
  document.getElementById('m-saved').textContent = tot > 0 ? ((totalP2P / tot) * 100).toFixed(1) + "%" : "0%";
}}

setInterval(() => {{
  if (pendingP2P === 0 && pendingHTTP === 0 && pendingFB === 0 && pendingPE === 0 && pendingSE === 0) return;
  const payload = {{
    slug: CFG.slug,
    token: CFG.token || "",
    quality: curQuality,
    p2p_bytes: pendingP2P,
    http_bytes: pendingHTTP,
    fallbacks: pendingFB,
    p2p_errors: pendingPE,
    segment_errors: pendingSE,
  }};
  pendingP2P = pendingHTTP = pendingFB = pendingPE = pendingSE = 0;
  fetch('/api/p2p/telemetry', {{
    method: 'POST',
    headers: {{ 'Content-Type': 'application/json' }},
    body: JSON.stringify(payload),
    keepalive: true
  }}).catch(() => {{}});
}}, 5000);

async function startPlayer() {{
  let HlsCtor = window.Hls;
  let useP2P = false;
  let p2pOpts = undefined;

  if (CFG.p2p && CFG.p2p.enabled) {{
    try {{
      const mod = await import("p2p-media-loader-hlsjs");
      if (mod && mod.HlsJsP2PEngine && mod.HlsJsP2PEngine.isSupported()) {{
        HlsCtor = mod.HlsJsP2PEngine.injectMixin(window.Hls);
        useP2P = true;
        p2pOpts = {{
          core: {{
            swarmId: CFG.p2p.swarm_id,
            announceTrackers: CFG.p2p.trackers,
            simultaneousP2PDownloads: CFG.p2p.simultaneous_p2p_downloads || 3,
            p2pNotReceivingBytesTimeoutMs: CFG.p2p.peer_timeout_ms || 3500,
            cachedSegmentsCount: CFG.p2p.cached_segments_count || 60,
            cachedSegmentExpiration: (CFG.p2p.cache_ttl_sec || 120) * 1000,
            rtcConfig: {{ iceServers: CFG.p2p.ice_servers || [] }}
          }},
          onHlsJsCreated(hls) {{
            if (hls.p2pEngine && hls.p2pEngine.addEventListener) {{
              const eng = hls.p2pEngine;
              eng.addEventListener("onPeerConnect", (d) => {{ if (d && d.peerId) peerIds.add(d.peerId); renderHud(); }});
              eng.addEventListener("onPeerClose", (d) => {{ if (d && d.peerId) peerIds.delete(d.peerId); renderHud(); }});
              eng.addEventListener("onPeerError", () => {{ pendingPE += 1; }});
              eng.addEventListener("onSegmentError", () => {{ pendingSE += 1; pendingFB += 1; }});
              eng.addEventListener("onChunkDownloaded", (bytesLength, downloadSource) => {{
                if (downloadSource === "p2p") {{
                  totalP2P += bytesLength;
                  pendingP2P += bytesLength;
                }} else {{
                  totalHTTP += bytesLength;
                  pendingHTTP += bytesLength;
                }}
                renderHud();
              }});
            }}
          }}
        }};
      }}
    }} catch (e) {{
      console.warn("P2P module load failed, using HTTP HLS fallback:", e);
      pendingPE += 1;
    }}
  }}

  if (useP2P) {{
    modeBadge.textContent = "P2P + HTTP Fallback";
    modeBadge.className = "badge p2p-on";
  }}

  if (HlsCtor && HlsCtor.isSupported()) {{
    const hlsCfg = {{
      enableWorker: true,
      liveSyncDurationCount: 3,
      liveMaxLatencyDurationCount: 8,
      manifestLoadingMaxRetry: 10,
      manifestLoadingRetryDelay: 1000,
    }};
    if (useP2P && p2pOpts) hlsCfg.p2p = p2pOpts;
    const hls = new HlsCtor(hlsCfg);
    hls.on(window.Hls.Events.LEVEL_SWITCHED, (_, data) => {{
      const lvl = hls.levels && hls.levels[data.level];
      if (lvl && lvl.height) curQuality = lvl.height + "p";
    }});
    hls.on(window.Hls.Events.ERROR, (_, data) => {{
      if (data.fatal) {{
        if (data.type === window.Hls.ErrorTypes.NETWORK_ERROR) hls.startLoad();
        else if (data.type === window.Hls.ErrorTypes.MEDIA_ERROR) hls.recoverMediaError();
      }}
    }});
    hls.loadSource(CFG.streamUrl);
    hls.attachMedia(video);
    hls.on(window.Hls.Events.MANIFEST_PARSED, () => video.play().catch(() => {{}}));
  }} else if (video.canPlayType("application/vnd.apple.mpegurl")) {{
    video.src = CFG.streamUrl;
    video.play().catch(() => {{}});
  }}
}}
startPlayer();
</script>
</body>
</html>"""
    return HTMLResponse(html)

# ==============================================================================
# 13. ASGI APP CONFIGURATION & SHUTDOWN HOOKS
# ==============================================================================

class StreamingCORSMiddleware:
    """Applies permissive CORS headers strictly to streaming/IPTV playback routes."""
    STREAM_PREFIXES = ("/live/", "/movie/", "/series/", "/playlist.m3u", "/get.php", "/player_api.php", "/xmltv.php", "/api/p2p/config/", "/api/p2p/telemetry", "/p2p/")

    def __init__(self, app):
        self.app = app

    def _is_stream_path(self, path: str) -> bool:
        if path.startswith(self.STREAM_PREFIXES):
            return True
        if path.startswith("/api/") or path in ("/", "/login"):
            return False
        # Matches /{username}/{password}/{stream_spec}
        return path.count("/") == 3 and len([seg for seg in path.split("/") if seg]) == 3

    async def __call__(self, scope, receive, send):
        if scope["type"] != "http":
            await self.app(scope, receive, send)
            return

        path = scope.get("path", "")
        if not self._is_stream_path(path):
            await self.app(scope, receive, send)
            return

        async def send_wrapper(message):
            if message["type"] == "http.response.start":
                headers = list(message.get("headers", []))
                existing_keys = {k.lower() for k, _ in headers}
                if b"access-control-allow-origin" not in existing_keys:
                    headers.append((b"access-control-allow-origin", b"*"))
                if b"access-control-allow-methods" not in existing_keys:
                    headers.append((b"access-control-allow-methods", b"GET, POST, HEAD, OPTIONS"))
                if b"access-control-allow-headers" not in existing_keys:
                    headers.append((b"access-control-allow-headers", b"*"))
                message["headers"] = headers
            await send(message)

        await self.app(scope, receive, send_wrapper)

routes = [
    Route("/", endpoint=page_dashboard, methods=["GET"]),
    Route("/login", endpoint=page_login, methods=["GET"]),
    Route("/api/login", endpoint=api_login, methods=["POST"]),
    Route("/api/logout", endpoint=api_logout, methods=["POST"]),
    Route("/api/metrics", endpoint=api_metrics, methods=["GET"]),
    Route("/api/channels", endpoint=api_list_channels, methods=["GET"]),
    Route("/api/channels", endpoint=api_create_channel, methods=["POST"]),
    Route("/api/channels/{id:int}", endpoint=api_update_channel, methods=["PUT"]),
    Route("/api/channels/{id:int}", endpoint=api_delete_channel, methods=["DELETE"]),
    Route("/api/channels/{id:int}/start", endpoint=api_start_channel, methods=["POST"]),
    Route("/api/channels/{id:int}/stop", endpoint=api_stop_channel, methods=["POST"]),
    Route("/api/channels/{id:int}/restart", endpoint=api_restart_channel, methods=["POST"]),
    Route("/api/channels/{id:int}/logs", endpoint=api_channel_logs, methods=["GET"]),
    Route("/api/channels/probe", endpoint=api_probe_channel_source, methods=["POST"]),
    Route("/api/upload_logo", endpoint=api_upload_logo, methods=["POST"]),
    Route("/api/test_logo", endpoint=api_test_logo, methods=["POST"]),
    Route("/api/users", endpoint=api_list_users, methods=["GET"]),
    Route("/api/users", endpoint=api_create_user, methods=["POST"]),
    Route("/api/users/{id:int}", endpoint=api_update_user, methods=["PUT"]),
    Route("/api/users/{id:int}/regenerate-token", endpoint=api_regenerate_user_token, methods=["POST"]),
    Route("/api/users/sessions", endpoint=api_user_sessions, methods=["GET"]),
    Route("/api/users/{id:int}", endpoint=api_delete_user, methods=["DELETE"]),
    Route("/api/system/change-password", endpoint=api_change_password, methods=["POST"]),
    Route("/api/system/install-service", endpoint=api_install_systemd, methods=["POST"]),
    Route("/api/settings", endpoint=api_get_settings, methods=["GET"]),
    Route("/api/settings", endpoint=api_update_settings, methods=["POST"]),
    Route("/api/settings/test-alert", endpoint=api_test_alert, methods=["POST"]),
    Route("/api/settings/cloudflare/restart", endpoint=api_restart_cloudflare, methods=["POST"]),
    Route("/api/backup/export", endpoint=api_backup_export, methods=["GET"]),
    Route("/api/backup/restore", endpoint=api_backup_restore, methods=["POST"]),
    Route("/api/scheduler/events", endpoint=api_list_scheduler_events, methods=["GET"]),
    Route("/api/scheduler/events", endpoint=api_create_scheduler_event, methods=["POST"]),
    Route("/api/scheduler/events/{id:int}", endpoint=api_delete_scheduler_event, methods=["DELETE"]),
    Route("/api/scheduler/settings", endpoint=api_update_scheduler_settings, methods=["POST"]),
    WebSocketRoute("/p2p/tracker", endpoint=ws_p2p_tracker),
    Route("/p2p/player/{slug}", endpoint=serve_p2p_player_page, methods=["GET"]),
    Route("/api/p2p/config/{slug}", endpoint=api_p2p_channel_config, methods=["GET", "OPTIONS"]),
    Route("/api/p2p/telemetry", endpoint=api_p2p_telemetry, methods=["POST", "OPTIONS"]),
    Route("/api/p2p/stats", endpoint=api_p2p_stats, methods=["GET"]),
    Route("/api/p2p/settings", endpoint=api_p2p_settings_update, methods=["POST"]),
    Route("/api/p2p/channels/{id:int}/toggle", endpoint=api_p2p_channel_toggle, methods=["POST"]),
    Route("/live/{slug}/drm.key", endpoint=serve_live_drm_key, methods=["GET", "OPTIONS"]),
    Route("/live/{slug}/{filename}", endpoint=serve_live_stream, methods=["GET", "OPTIONS"]),
    Route("/live/{slug}", endpoint=serve_live_stream, methods=["GET", "OPTIONS"]),
    Route("/playlist.m3u", endpoint=generate_m3u_playlist, methods=["GET"]),
    Route("/get.php", endpoint=generate_m3u_playlist, methods=["GET"]),
    Route("/xmltv.php", endpoint=serve_xmltv_epg, methods=["GET"]),
    Route("/api/xtream/categories", endpoint=api_xtream_categories, methods=["POST"]),
    Route("/api/xtream/streams", endpoint=api_xtream_streams, methods=["POST"]),
    Route("/api/xtream/import", endpoint=api_xtream_import, methods=["POST"]),
    Route("/player_api.php", endpoint=xtream_player_api, methods=["GET", "POST"]),
    Route("/api/monitor/overview", endpoint=api_monitor_overview, methods=["GET"]),
    Route("/api/monitor/kick", endpoint=api_monitor_kick, methods=["POST"]),
    Route("/api/monitor/relay/stop", endpoint=api_monitor_stop_relay, methods=["POST"]),
    Route("/api/logs/audit", endpoint=api_logs_audit, methods=["GET"]),
    Route("/api/logs/unblock", endpoint=api_logs_unblock, methods=["POST"]),
    Route("/api/xtream/proxy/config", endpoint=api_xtream_proxy_config_get, methods=["GET"]),
    Route("/api/xtream/proxy/config", endpoint=api_xtream_proxy_config_save, methods=["POST"]),
    Route("/api/xtream/proxy/test", endpoint=api_xtream_proxy_test, methods=["POST"]),
    Route("/api/xtream/proxy/refresh_cache", endpoint=api_xtream_proxy_refresh_cache, methods=["POST"]),
    Route("/api/xtream/proxy/warm_cache", endpoint=api_xtream_proxy_warm_cache, methods=["POST"]),
    Route("/xtream/hls/{username}/{password}", endpoint=serve_xtream_hls_proxy, methods=["GET", "HEAD", "OPTIONS"]),
    Route("/live/{username}/{password}/{slug}/{filename}", endpoint=serve_xtream_live_segment, methods=["GET", "HEAD", "OPTIONS"]),
    Route("/live/{username}/{password}/{stream_spec}", endpoint=serve_xtream_live_stream, methods=["GET", "HEAD", "OPTIONS"]),
    Route("/movie/{username}/{password}/{stream_spec}", endpoint=serve_xtream_movie_stream, methods=["GET", "HEAD", "OPTIONS"]),
    Route("/series/{username}/{password}/{stream_spec}", endpoint=serve_xtream_series_stream, methods=["GET", "HEAD", "OPTIONS"]),
    Route("/{username}/{password}/{stream_spec}", endpoint=serve_xtream_live_stream, methods=["GET", "HEAD", "OPTIONS"]),
]

from contextlib import asynccontextmanager

@asynccontextmanager
async def app_lifespan(_app):
    StreamSupervisor.start_watchdog()

    def _auto_start_channels():
        time.sleep(1.5)
        for ch in JsonDB.get_channels():
            if int(ch.get("auto_start", 0) or 0) == 1:
                try:
                    StreamSupervisor.start_stream(ch["id"])
                except Exception as e:
                    print(f"[!] Auto-start failed for channel {ch.get('slug')}: {e}")

    threading.Thread(target=_auto_start_channels, daemon=True).start()
    try:
        yield
    finally:
        SchedulerSupervisor.stop()
        CloudflareTunnelManager.stop()
        StreamSupervisor.shutdown_all()
        await XtreamProxyManager.close_client()

app = Starlette(
    routes=routes,
    middleware=[Middleware(StreamingCORSMiddleware)],
    lifespan=app_lifespan,
)

def graceful_exit(signum, frame):
    print("\n[*] Stopping IPTV Panel, Cloudflare Tunnel, Scheduler, and active FFmpeg streams...")
    SchedulerSupervisor.stop()
    CloudflareTunnelManager.stop()
    StreamSupervisor.shutdown_all()
    sys.exit(0)

signal.signal(signal.SIGINT, graceful_exit)
signal.signal(signal.SIGTERM, graceful_exit)

def main():
    import argparse
    parser = argparse.ArgumentParser(description="IPTV Rebroadcast Panel Server")
    parser.add_argument("port_pos", nargs="?", type=int, default=None, help="Server port (positional: e.g. python3 main.py 8080)")
    parser.add_argument("--host", default=None, help="Binding host (default 0.0.0.0)")
    parser.add_argument("--port", type=int, default=None, help="Server port (e.g. python3 main.py --port 8080)")
    parser.add_argument("--no-tunnel", action="store_true", help="Disable Cloudflare Tunnel")
    parser.add_argument("--install-service", action="store_true", help="Install systemd service directly and exit")
    args = parser.parse_args()

    # Port & Host Resolution:
    # 1. Positional or flag CLI argument (e.g. python3 main.py 8080 OR --port 8080)
    # 2. SERVER_PORT constant defined at the end of this file (SERVER_PORT = 8080)
    port = args.port or args.port_pos or SERVER_PORT
    host = args.host or SERVER_HOST

    if args.install_service:
        script_path = os.path.abspath(__file__)
        work_dir = os.path.dirname(script_path)
        content = f"""[Unit]
Description=IPTV Rebroadcast Panel Service
After=network.target

[Service]
Type=simple
WorkingDirectory={work_dir}
ExecStart="{sys.executable}" "{script_path}" --port {port}
Restart=always
RestartSec=5
LimitNOFILE=65535

[Install]
WantedBy=multi-user.target
"""
        target = "/etc/systemd/system/iptv-panel.service"
        try:
            with open(target, "w", encoding="utf-8") as f:
                f.write(content)
            subprocess.check_call(["systemctl", "daemon-reload"])
            subprocess.check_call(["systemctl", "enable", "--now", "iptv-panel.service"])
            print(f"[+] Systemd service installed and started on port {port} successfully!")
        except Exception as e:
            print(f"[!] Could not install systemd service: {e}")
            print(f"You can copy the configuration manually to {target}")
        sys.exit(0)

    # Start Cloudflare Tunnel if configured in panel settings or CUSTOM_DOMAIN default token
    if not args.no_tunnel and (JsonDB.get_setting("cloudflare_tunnel_token", "").strip() or CLOUDFLARE_TUNNEL_TOKEN.strip()):
        CloudflareTunnelManager.start()

    # Start Channel Event Scheduler
    SchedulerSupervisor.start()

    active_domain = JsonDB.get_setting("custom_domain", "").strip() or CUSTOM_DOMAIN
    domain_banner_part = ""
    if active_domain:
        if not active_domain.startswith("http://") and not active_domain.startswith("https://"):
            active_domain = "https://" + active_domain
        domain_banner_part = f"""
  [*] DOMAIN ACCESS (Cloudflare / Custom Domain):
      Domain Dashboard URL:    {active_domain}
      Domain M3U Playlist:     {active_domain.rstrip('/')}/playlist.m3u"""

    banner = f"""
================================================================================
          ██╗██████╗ ████████╗██╗   ██╗    ██████╗  █████╗ ███╗   ██╗███████╗██╗     
          ██║██╔══██╗╚══██╔══╝██║   ██║    ██╔══██╗██╔══██╗████╗  ██║██╔════╝██║     
          ██║██████╔╝   ██║   ██║   ██║    ██████╔╝███████║██╔██╗ ██║█████╗  ██║     
          ██║██╔═══╝    ██║   ╚██╗ ██╔╝    ██╔═══╝ ██╔══██║██║╚██╗██║██╔══╝  ██║     
          ██║██║        ██║    ╚████╔╝     ██║     ██║  ██║██║ ╚████║███████╗███████╗
          ╚═╝╚═╝        ╚═╝     ╚═══╝      ╚═╝     ╚═╝  ╚═╝╚═╝  ╚═══╝╚══════╝╚══════╝
================================================================================
  [+] Server Public IP:        {VPS_PUBLIC_IP}
  [+] Active Port:             {port}
  [+] Platform:                {platform.system()} ({platform.release()})
  [+] Python Version:          {sys.version.split()[0]}
  [+] FFmpeg Binary:           {FFMPEG_PATH}
  [+] Streams Directory:       {STREAMS_DIR}
  [+] JSON Database:           {JSON_DB_PATH}
--------------------------------------------------------------------------------
  [*] DASHBOARD ACCESS:
      Direct Server URL:       http://{VPS_PUBLIC_IP}:{port}
      Local Access URL:        http://127.0.0.1:{port}{domain_banner_part}

  [*] INITIAL ADMIN ACCOUNT:
      Username:                admin
      Password:                (Printed on first run above, or set via ADMIN_PASSWORD)
      (Change your password in the dashboard after initial login)

  [*] IPTV CLIENT M3U PLAYLISTS:
      Direct Server Playlist:  {active_domain.rstrip('/') + '/playlist.m3u' if active_domain else f'http://{VPS_PUBLIC_IP}:{port}/playlist.m3u'}
================================================================================
"""
    print(banner)

    try:
        uvicorn.run(
            app,
            host=host,
            port=port,
            log_level="info",
            access_log=False
        )
    except OSError as e:
        alt_port = 8000 if port != 8000 else 8081
        print(f"\n[!] Port {port} is already in use or requires root privileges ({e}).")
        print(f"[*] Trying fallback port {alt_port} -> http://127.0.0.1:{alt_port}")
        uvicorn.run(
            app,
            host=host,
            port=alt_port,
            log_level="info",
            access_log=False
        )

# ==============================================================================
# 14. إعداد وتحديد منفذ السيرفر (SERVER PORT & HOST CONFIGURATION)
# يمكنك تغيير رقم المنفذ (Port) هنا مباشرة بكل سهولة في نهاية الكود:
# إذا كان بورت 80 مشغولاً بسيرفر آخر (مثل Apache أو Nginx)، يمكنك تغييره هنا إلى 8080 أو 8000 أو 8888 أو أي بورت تريده:
# ==============================================================================
SERVER_PORT = 8080
SERVER_HOST = "0.0.0.0"

if __name__ == "__main__":
    main()
