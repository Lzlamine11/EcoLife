import random
import discord
from discord.ext import commands

intents = discord.Intents.default()
intents.message_content = True

bot = commands.Bot(command_prefix="$", intents=intents)


@bot.event
async def on_ready():
    print(f"EcoLife conectado com sucesso como {bot.user}!")
    

@bot.command()
async def reutilizar(ctx):
    ideias = [
        " Transforme garrafas PET em vasos para plantas!",
        " Use caixas de papelão para organizar seus objetos.",
        " Transforme potes de vidro em porta-lápis.",
        " Transforme roupas antigas em panos de limpeza.",
        " Use latas vazias como porta-objetos."
    ]

    await ctx.send(
        f" **Ideia de Reutilização:**\n{random.choice(ideias)}"
    )


# 🌎 DICAS ECOLÓGICAS
@bot.command()
async def dicas(ctx):
    dicas_eco = [
        " Plante árvores e cuide das plantas.",
        " Apague as luzes quando sair de um cômodo.",
        " Utilize sacolas reutilizáveis.",
        " Separe o lixo reciclável do lixo comum.",
        " Evite banhos muito demorados.",
        " Evite desperdiçar alimentos!",
        " Feche a torneira enquanto escova os dentes."
    ]

    await ctx.send(
        f" **Dica Ecológica:**\n{random.choice(dicas_eco)}"
    )


@bot.command()
async def economia(ctx):
    dicas = [
        " **Água:** Feche a torneira enquanto escova os dentes.",
        " **Água:** Reduza o tempo no banho para economizar água.",
        " **Energia:** Desligue aparelhos quando não estiver usando.",
        " **Energia:** Troque lâmpadas antigas por modelos de LED."
    ]

    await ctx.send(
        f" **Dica de Economia:**\n{random.choice(dicas)}"
    )


# 🌿 GUIA DE HORTA
@bot.command()
async def horta(ctx, planta: str = None):
    guia_horta = {
        "manjericao": " **Manjericão:** Precisa de pelo menos 4h de sol direto por dia. Regue quando a terra estiver seca.",
        "alface": " **Alface:** Gosta de sol da manhã e solo úmido, mas não encharcado.",
        "cebolinha": " **Cebolinha:** Corte as folhas com tesoura para estimular novos crescimentos.",
        "tomate": " **Tomate Cereja:** Precisa de bastante sol e um vaso fundo."
    }

    if planta and planta.lower() in guia_horta:
        await ctx.send(guia_horta[planta.lower()])
    else:
        await ctx.send(
            " **Guia HortaBot:** Escolha uma planta:\n"
            "`$horta manjericao` | `$horta alface` | "
            "`$horta cebolinha` | `$horta tomate`"
        )


# 🗑️ TEMPO DE DECOMPOSIÇÃO
@bot.command()
async def decomposicao(ctx, material: str = None):
    tempos = {
        "papel": " **Papel:** De 3 a 6 meses.",
        "chiclete": " **Chiclete:** Cerca de 5 anos.",
        "lata": " **Lata de Alumínio:** Mais de 200 anos.",
        "plastico": " **Plástico:** Pode levar centenas de anos.",
        "vidro": " **Vidro:** Tempo indeterminado.",
        "garrafa": " **Garrafa PET:** Centenas de anos.",
        "casca": " **Casca de banana:** Algumas semanas.",
        "sacola": " **Sacola plástica:** Décadas a centenas de anos."
    }

    if material and material.lower() in tempos:
        await ctx.send(
            f" **Tempo de Decomposição:**\n{tempos[material.lower()]}"
        )
    else:
        await ctx.send(
            " **Consulta de Decomposição:**\n"
            "Escolha um material:\n"
            "`$decomposicao papel` | `$decomposicao chiclete` | "
            "`$decomposicao lata` | `$decomposicao plastico` | "
            "`$decomposicao vidro` | `$decomposicao garrafa` | "
            "`$decomposicao casca` | `$decomposicao sacola`"
        )


bot.run("MTU3NzgwOTU2MjcxNzY1MTE3Nw.GSIE9d.V-SDh0bmWMrEvsKOkJMLm7mU5x99muNKKbxejQ")
