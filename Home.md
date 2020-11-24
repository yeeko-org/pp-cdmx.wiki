Welcome to the pp-cdmx wiki!


manual de uso:
"""
script de eficiencia de la busqueda de referencias

procesado de un año entero de informacion:

esto crea todas las cuantas publicas de el año, relacionado a cada
delegacion, subiendo a google vision los archivos para generar un registro
de la infromacion analizada.

los archivos deven estar todos en la misma carpeta y tener un formato muy
espesifico de nombre:
    formato:
        PP - {{year}} - {{shortname}}_{{numero de pagina}}.png
        year a 4 digitos
        shortname exacto de la delegacion en la db
        numero de pagina a 4 digitos
    ejemplo:
        PP - 2018 - IZT_0003.png
"""
from vision.get_columns import get_year_data_v2

period_pp_year = 2018
th = False
mypath = u"C:\\git\\Cuenta pública (PDF´s 2018)\\rules\\"
get_year_data_v2(mypath, pp_year=period_pp_year, th=th)


"""
Revicion de la calidad de las referencias

las referencias se toman a partir de la base de datos, se puede personalizar
los bloques por año y testear cuantas delegaciones las obtienen, para poder
determinar si es necesario adaptarlas
"""
from period.models import PeriodPP
from pprint import pprint

period = PeriodPP.objects.get(year=2018)
# indices de precicion para las primeras paginas
pprint(period.test_references(reset=True))


"""
si los resultados no son satisfactorios, se puede depurar las referencias
"""
# Nombre de las paginas donde no encontro la referencia indicada
print[image.path for image in period.images_without_reference("ammounts")]

# metodos de depuracion de referencias
lost_ref_images = period.images_without_reference("ammounts")
image_wo_ref = lost_ref_images[0]
ref = image_wo_ref.find_block(
    u"gobierno",  # palabra o frace a buscar
    similar_value_min=0.5,  # Valor minimo aceptable
    show_options=True,  # Se mostraran los impresos de las opciones
    single_word=False,  # Se permite la busqueda avanzada por palabra
)

"""
obtencion de la infromacion base, depuracion de limites
para este paso es necesario tener registrada la alineacion y las
columnas a ignorar si existen variantes
"""

# Periodo completo
from period.models import PeriodPP
period = PeriodPP.objects.get(year=2018)
period.process_all_accounts(reset=True)

# por cuenta publica
from public_account.models import PublicAccount
public_account = PublicAccount.objects.get(id=4)
public_account.column_formatter_v2(reset=True)
