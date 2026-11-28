---
layout: post
title: Пара слов о неизмеримом
date: 2026-02-07 08:27:28 +03:00
categories:
  - заметки
  - смысл жизни
---

Кто скажет, что идеальных углов в природе не существует? Эта математическая абстракция выражается в принципах вращения часовых колёс. Такое положение дел роднит мои орловские настенные часы с древними гномонами. Угол падения солнечных лучей или  углы зубчатых шестерёнок, вращающих стрелки - всё одно.  История часового дела - удивительное дело! Делов-то было: синхронизировать пружины и колёса с суточным ритмом планеты. Это важно, т.к.  ответ на вопрос "как измерять?" во многом даёт ответ на вопрос "как жить?".

Какое-то время назад (странное выражение) я позвонил своему старинному другу и не пригласил, а просто взмолил, прийти на наши машукские скалы выпить вина и полюбоваться на закат. В былые времена такая просьба не вызвала бы никаких затруднений.  Сейчас же нам пришлось сосредоточенно высвобождать руки, ноги и головы из липких сетей своих графиков и расписаний. Но, главное - встретились. Сидим в безветрии на тёплой скале. Закат догорает, Эльбрус полыхает, машукские деревья тихо желтеют и умопомрачительно пахнут. Внизу зажигаются разноцветные огоньки реклам и витрин. Над городом течёт наш дружеский разговор. В тот миг я своими глазами видел процессы небесного часового механизма: день угасал, ночь робко выбиралась на поверхность из-за горной цепи. В то же время (странное выражение) я чувствовал дыхание вечности. Что-то, на чём держится движение светил, было в тот вечер разлито вокруг. Как хорошо, что это не измерить, но можно просто прожить.

<!-- Галерея изображений -->
<div class="gallery-container">
  <div class="gallery-wrapper">
    <div class="gallery-slides">
      {% assign photo_indices = "01,02,03,04,05,06,07,08,09,10" | split: "," %}
      {% for i in photo_indices %}
      <div class="gallery-slide">
        <img src="{{ site.baseurl }}/assets/images/posts/para-slov-o-neizmerimom/{{ i }}.jpg" alt="Фото {{ i }}" loading="lazy">
      </div>
      {% endfor %}
    </div>
    <button class="gallery-prev">❮</button>
    <button class="gallery-next">❯</button>
  </div>
  <div class="gallery-dots">
    {% for i in photo_indices %}
    <span class="dot" data-index="{{ forloop.index0 }}"></span>
    {% endfor %}
  </div>
</div>

<style>
.gallery-container {
  max-width: 800px;
  margin: 2rem auto;
  position: relative;
}

.gallery-wrapper {
  position: relative;
  overflow: hidden;
  border-radius: 8px;
  box-shadow: 0 2px 10px rgba(0,0,0,0.1);
}

.gallery-slides {
  display: flex;
  transition: transform 0.3s ease;
}

.gallery-slide {
  flex: 0 0 100%;
  height: 520px;
  background: #111;
  display: flex;
  align-items: center;
  justify-content: center;
}

.gallery-slide img {
  max-width: 100%;
  max-height: 100%;
  object-fit: contain;
  display: block;
}

.gallery-prev, .gallery-next {
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
  background: rgba(0,0,0,0.5);
  color: white;
  border: none;
  width: 40px;
  height: 40px;
  border-radius: 50%;
  cursor: pointer;
  font-size: 18px;
  transition: background 0.3s;
  z-index: 10;
}

.gallery-prev:hover, .gallery-next:hover {
  background: rgba(0,0,0,0.8);
}

.gallery-prev { left: 10px; }
.gallery-next { right: 10px; }

.gallery-prev:disabled, .gallery-next:disabled {
  opacity: 0.3;
  cursor: not-allowed;
}

.gallery-dots {
  display: flex;
  justify-content: center;
  gap: 8px;
  margin-top: 1rem;
}

.dot {
  width: 10px;
  height: 10px;
  border-radius: 50%;
  background: #ccc;
  cursor: pointer;
  transition: background 0.3s;
}

.dot.active {
  background: #333;
}
</style>

<script>
document.addEventListener('DOMContentLoaded', function() {
  const slides = document.querySelector('.gallery-slides');
  const prevBtn = document.querySelector('.gallery-prev');
  const nextBtn = document.querySelector('.gallery-next');
  const dots = document.querySelectorAll('.dot');
  let currentIndex = 0;
  const totalSlides = slides.children.length;

  function updateGallery() {
    slides.style.transform = `translateX(-${currentIndex * 100}%)`;
    prevBtn.disabled = currentIndex === 0;
    nextBtn.disabled = currentIndex === totalSlides - 1;
    dots.forEach((dot, index) => {
      dot.classList.toggle('active', index === currentIndex);
    });
  }

  prevBtn.addEventListener('click', () => {
    if (currentIndex > 0) { currentIndex--; updateGallery(); }
  });

  nextBtn.addEventListener('click', () => {
    if (currentIndex < totalSlides - 1) { currentIndex++; updateGallery(); }
  });

  dots.forEach((dot, index) => {
    dot.addEventListener('click', () => { currentIndex = index; updateGallery(); });
  });

  updateGallery();
});
</script>
