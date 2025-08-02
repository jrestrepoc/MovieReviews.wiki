from django.shortcuts import render
from .models import Movie

def home(request):
    search_term = request.GET.get('searchMovie')
    if search_term:
        movies = Movie.objects.filter(title__icontains=search_term)
    else:
        movies = Movie.objects.all()

    return render(request, 'home.html', {'name': 'Jerónimo', 'movies': movies, 'searchTerm': search_term})
