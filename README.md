import pandas as pd
import plotly.express as px
import plotly.graph_objects as go
from dash import Dash, dcc, html, dash_table

# Lendo o arquivo em um DataFrame
df = pd.read_csv(r'C:\Users\micha\Downloads\ecommerce_estatistica.csv.csv')

# Colunas usadas na correlação
colunas_corr = [
    'Nota',
    'N_Avaliações',
    'Desconto',
    'Preço',
    'Qtd_Vendidos_Cod',
    'Nota_MinMax',
    'N_Avaliações_MinMax',
    'Desconto_MinMax',
    'Preço_MinMax'
]

# Mantém apenas as colunas que realmente existem no arquivo
colunas_corr = [col for col in colunas_corr if col in df.columns]

# Matriz de correlação
corr = df[colunas_corr].corr()

# Top 10 marcas
top_marcas = df['Marca'].value_counts().head(10).reset_index()
top_marcas.columns = ['Marca', 'Quantidade']

# Top materiais
top_materiais = df['Material'].value_counts().head(6).reset_index()
top_materiais.columns = ['Material', 'Quantidade']

# Criando os gráficos com Plotly

fig_histograma = px.histogram(
    df,
    x='Preço',
    nbins=20,
    marginal='box',
    title='Histograma dos Preços',
    labels={'Preço': 'Preço'}
)

fig_dispersao = px.scatter(
    df,
    x='N_Avaliações',
    y='Qtd_Vendidos_Cod',
    title='Dispersão: Número de Avaliações x Quantidade Vendida',
    labels={
        'N_Avaliações': 'Número de Avaliações',
        'Qtd_Vendidos_Cod': 'Quantidade Vendida'
    },
    opacity=0.7
)

fig_heatmap = px.imshow(
    corr,
    text_auto='.2f',
    color_continuous_scale='RdBu_r',
    title='Mapa de Calor das Correlações'
)

fig_barras = px.bar(
    top_marcas,
    x='Quantidade',
    y='Marca',
    orientation='h',
    title='Top 10 Marcas Mais Frequentes',
    labels={
        'Quantidade': 'Quantidade de Produtos',
        'Marca': 'Marca'
    }
)

fig_barras.update_layout(
    yaxis={'categoryorder': 'total ascending'}
)

fig_pizza = px.pie(
    top_materiais,
    names='Material',
    values='Quantidade',
    title='Distribuição dos Principais Materiais',
    hole=0.3
)

fig_densidade = px.histogram(
    df,
    x='Desconto',
    nbins=30,
    histnorm='density',
    title='Distribuição dos Descontos',
    labels={'Desconto': 'Desconto'}
)

fig_densidade.update_traces(opacity=0.75)

fig_regressao = px.scatter(
    df,
    x='Preço',
    y='Qtd_Vendidos_Cod',
    trendline='ols',
    title='Regressão: Preço x Quantidade Vendida',
    labels={
        'Preço': 'Preço',
        'Qtd_Vendidos_Cod': 'Quantidade Vendida'
    },
    opacity=0.7
)

# Aplicação Dash
app = Dash(__name__)

app.layout = html.Div(
    style={
        'fontFamily': 'Arial, sans-serif',
        'backgroundColor': '#f5f6f8',
        'padding': '24px'
    },
    children=[
        html.H1(
            'Dashboard de Estatísticas do E-commerce',
            style={
                'textAlign': 'center',
                'color': '#222',
                'marginBottom': '8px'
            }
        ),

        html.P(
            'Visualização interativa dos dados de produtos, preços, avaliações, descontos e vendas.',
            style={
                'textAlign': 'center',
                'color': '#555',
                'marginBottom': '30px'
            }
        ),

        html.Div(
            style={
                'display': 'grid',
                'gridTemplateColumns': 'repeat(4, 1fr)',
                'gap': '16px',
                'marginBottom': '24px'
            },
            children=[
                html.Div(
                    style={
                        'backgroundColor': 'white',
                        'padding': '18px',
                        'borderRadius': '8px',
                        'boxShadow': '0 2px 8px rgba(0,0,0,0.08)'
                    },
                    children=[
                        html.H3('Produtos', style={'margin': 0}),
                        html.P(f'{len(df):,}'.replace(',', '.'), style={'fontSize': '26px', 'fontWeight': 'bold'})
                    ]
                ),

                html.Div(
                    style={
                        'backgroundColor': 'white',
                        'padding': '18px',
                        'borderRadius': '8px',
                        'boxShadow': '0 2px 8px rgba(0,0,0,0.08)'
                    },
                    children=[
                        html.H3('Preço Médio', style={'margin': 0}),
                        html.P(f'R$ {df["Preço"].mean():.2f}', style={'fontSize': '26px', 'fontWeight': 'bold'})
                    ]
                ),

                html.Div(
                    style={
                        'backgroundColor': 'white',
                        'padding': '18px',
                        'borderRadius': '8px',
                        'boxShadow': '0 2px 8px rgba(0,0,0,0.08)'
                    },
                    children=[
                        html.H3('Nota Média', style={'margin': 0}),
                        html.P(f'{df["Nota"].mean():.2f}', style={'fontSize': '26px', 'fontWeight': 'bold'})
                    ]
                ),

                html.Div(
                    style={
                        'backgroundColor': 'white',
                        'padding': '18px',
                        'borderRadius': '8px',
                        'boxShadow': '0 2px 8px rgba(0,0,0,0.08)'
                    },
                    children=[
                        html.H3('Desconto Médio', style={'margin': 0}),
                        html.P(f'{df["Desconto"].mean():.2f}', style={'fontSize': '26px', 'fontWeight': 'bold'})
                    ]
                )
            ]
        ),

        dcc.Tabs(
            children=[
                dcc.Tab(
                    label='Preços',
                    children=[
                        dcc.Graph(figure=fig_histograma)
                    ]
                ),

                dcc.Tab(
                    label='Dispersão',
                    children=[
                        dcc.Graph(figure=fig_dispersao)
                    ]
                ),

                dcc.Tab(
                    label='Correlação',
                    children=[
                        dcc.Graph(figure=fig_heatmap)
                    ]
                ),

                dcc.Tab(
                    label='Marcas',
                    children=[
                        dcc.Graph(figure=fig_barras)
                    ]
                ),

                dcc.Tab(
                    label='Materiais',
                    children=[
                        dcc.Graph(figure=fig_pizza)
                    ]
                ),

                dcc.Tab(
                    label='Descontos',
                    children=[
                        dcc.Graph(figure=fig_densidade)
                    ]
                ),

                dcc.Tab(
                    label='Regressão',
                    children=[
                        dcc.Graph(figure=fig_regressao)
                    ]
                ),

                dcc.Tab(
                    label='Tabela',
                    children=[
                        html.Div(
                            style={'padding': '20px'},
                            children=[
                                dash_table.DataTable(
                                    data=df.head(100).to_dict('records'),
                                    columns=[
                                        {'name': col, 'id': col}
                                        for col in df.columns
                                    ],
                                    page_size=10,
                                    filter_action='native',
                                    sort_action='native',
                                    style_table={
                                        'overflowX': 'auto'
                                    },
                                    style_cell={
                                        'textAlign': 'left',
                                        'padding': '8px',
                                        'fontFamily': 'Arial',
                                        'fontSize': '14px'
                                    },
                                    style_header={
                                        'backgroundColor': '#222',
                                        'color': 'white',
                                        'fontWeight': 'bold'
                                    }
                                )
                            ]
                        )
                    ]
                )
            ]
        )
    ]
)
if __name__ == '__main__':
    app.run(debug=True)



"""Run envio.app
http://127.0.0.1:8050 """
