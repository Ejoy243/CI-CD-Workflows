FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
WORKDIR /src
COPY . .
# CHANGE ME: path to your web project
RUN dotnet publish src/MyApp/MyApp.csproj --configuration Release --output /out

FROM mcr.microsoft.com/dotnet/aspnet:10.0
WORKDIR /app
COPY --from=build /out .
USER $APP_UID
# ASP.NET Core images listen on 8080 by default
EXPOSE 8080
# CHANGE ME: your project name
ENTRYPOINT ["dotnet", "MyApp.dll"]
