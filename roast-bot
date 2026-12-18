"""
Roast Bot (Free Version — No API costs)
----------------------------------------
A Discord bot that replies to messages in a designated channel with a
random playful Hinglish roast, picked from a built-in list. No AI API
calls, no ongoing cost — just the free Discord bot token.

This bot is built for LIGHTHEARTED fun, not genuine harassment:
- No gaalis, no slurs, no hate speech, nothing targeting caste/religion/
  region/gender/disability/etc.
- Roasts are witty "friends clowning on each other" style, not cruelty.
- Only responds in the channel you explicitly designate.

Install:
    pip install discord.py flask

Run:
    export BOT_TOKEN="your-discord-bot-token"
    python roast_bot.py

Usage in Discord:
    /set channel:#ai     -> designates #ai as the roast channel
    /unset               -> turns it off
"""

import os
import random
import logging
import threading

from flask import Flask
import discord
from discord import app_commands

logging.basicConfig(level=logging.INFO, format="%(asctime)s [%(levelname)s] %(message)s")
log = logging.getLogger("roast_bot")

BOT_TOKEN = os.environ.get("BOT_TOKEN", "")

# Playful Hinglish roasts — no gaalis, no slurs, no hate speech.
ROASTS = [
    "bhai yeh kya bakchodi hai, apna scene seedha kar pehle 😭",
    "itna natak? bhai tu toh seedha serial mein hona chahiye tha",
    "aukat dekh apni aur phir baat kar",
    "full tension le liya bhai, chill maar thoda",
    "yeh insaan khud ko kya samajhta hai, scene toh dekho iska",
    "bhasad mat macha yaha, shanti se baith",
    "bro ek number ka drama queen nikla",
    "itni confidence kaha se aati hai bina kaam ke",
    "tu toh seedha comedy circus join kar le bhai",
    "ye log khud hi apna L lete hain har baar",
    "bhai tera logic dekh ke hasi aa rahi hai",
    "scene itna seedha tha, phir bhi twist kaise kar diya",
    "tu bol raha hai aur sab chup chap suno, waah kya confidence hai",
    "iske baatein sunke lagta hai comedy class chal rahi hai",
    "bhai apna remote le aur khud ko mute kar le thodi der",
    "itni overacting toh bollywood mein bhi nahi hoti",
    "scene create karne mein PhD kar rakhi hai isne",
    "tu toh apne hi jaal mein phas gaya bhai",
    "itna bada statement aur proof zero",
    "bhai confidence hai par content nahi hai",
    "khud hi gira, khud hi uthaya, khud hi award de diya apne ko",
    "ye insaan har baat ko drama banane ka ustad hai",
    "tera scene dekh ke Netflix bhi sharma jaye",
    "bhai tu toh plot twist nikla iss group ka",
    "itna bada dialogue, result zero bata",
    "chill kar bhai, yaha koi finals nahi chal rahe",
    "tu bol raha hai confidence se, galat bol raha hai utni hi",
    "bhai apna point bhi tujhe nahi pata, baat kya kar raha hai",
    "itni energy sahi jagah lagayi hoti toh kuch ban jata",
    "scene mast bana diya bina wajah ke, legend hai tu",
]

intents = discord.Intents.default()
intents.message_content = True


class RoastBot(discord.Client):
    def __init__(self):
        super().__init__(intents=intents)
        self.tree = app_commands.CommandTree(self)
        self.roast_channels: dict[int, int] = {}  # guild_id -> channel_id

    async def setup_hook(self):
        await self.tree.sync()


client = RoastBot()


def generate_roast() -> str:
    return random.choice(ROASTS)


@client.event
async def on_ready():
    log.info(f"Logged in as {client.user} (id: {client.user.id})")


@client.event
async def on_message(message: discord.Message):
    if message.author.bot:
        return
    if not message.guild:
        return

    roast_channel_id = client.roast_channels.get(message.guild.id)
    if roast_channel_id is None or message.channel.id != roast_channel_id:
        return

    await message.reply(generate_roast(), mention_author=False)


# ---------------------------------------------------------------------------
# SLASH COMMANDS
# ---------------------------------------------------------------------------

@client.tree.command(name="set", description="Set the channel where the roast bot replies to messages")
@app_commands.describe(channel="The channel to activate roasting in")
@app_commands.checks.has_permissions(manage_guild=True)
async def set_cmd(interaction: discord.Interaction, channel: discord.TextChannel):
    if not interaction.guild:
        await interaction.response.send_message("Run this inside a server.", ephemeral=True)
        return

    client.roast_channels[interaction.guild.id] = channel.id
    await interaction.response.send_message(
        f"🔥 Roast mode activated in {channel.mention}. Say something in there and get clapped back at."
    )
    log.info(f"Set roast channel to {channel.id} for guild {interaction.guild.id}")


@client.tree.command(name="unset", description="Turn off the roast bot for this server")
@app_commands.checks.has_permissions(manage_guild=True)
async def unset_cmd(interaction: discord.Interaction):
    if interaction.guild and interaction.guild.id in client.roast_channels:
        del client.roast_channels[interaction.guild.id]
        await interaction.response.send_message("Roast mode turned off.")
    else:
        await interaction.response.send_message("Roast mode wasn't on.", ephemeral=True)


@set_cmd.error
@unset_cmd.error
async def perms_error(interaction: discord.Interaction, error):
    if isinstance(error, app_commands.MissingPermissions):
        await interaction.response.send_message("You need **Manage Server** permission to use this.", ephemeral=True)
    else:
        raise error


# ---------------------------------------------------------------------------
# KEEP-ALIVE WEB SERVER (so Render's free Web Service sees an open port)
# ---------------------------------------------------------------------------

_keepalive_app = Flask(__name__)


@_keepalive_app.route("/")
def _keepalive_root():
    return "Roast bot is alive."


def _run_keepalive():
    port = int(os.environ.get("PORT", 8080))
    _keepalive_app.run(host="0.0.0.0", port=port)


def start_keepalive():
    t = threading.Thread(target=_run_keepalive)
    t.daemon = True
    t.start()


def main():
    if not BOT_TOKEN:
        raise SystemExit("Set the BOT_TOKEN environment variable before running.")
    start_keepalive()
    client.run(BOT_TOKEN)


if __name__ == "__main__":
    main()
