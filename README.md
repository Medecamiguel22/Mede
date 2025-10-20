import pygame
import sys
import math
import random
from collections import deque

# --------------------
# Config
# --------------------
SCREEN_WIDTH = 1920
SCREEN_HEIGHT = 1080
FPS = 160

PLAYER_SPEED = 340.0
ENEMY_SPEED = 90.0
SHURIKEN_SPEED = 50

SPAWN_INTERVAL_MS = 900         # how often new Zeds spawn (infinite over time)
MAX_ACTIVE_ENEMIES = 20       # soft cap for performance; still "infinite" long-term
FONT_SIZE = 20

# Q combo config
Q_RESET_MS = 1800  # if too long between casts, reset combo (ms)
SWORD_WAVE_SPEED = 520.0
SWORD_WAVE_RANGE = 520
SWORD_WAVE_RADIUS = 10
TORNADO_SPEED = 400.00
TORNADO_RADIUS = 42
TORNADO_DURATION_MS = 900
TORNADO_KNOCKBACK = 100
SWORD_WAVE_DAMAGE = 100
TORNADO_DAMAGE = 100

# --------------------
# Helpers
# --------------------
def vec_from_to(src, dst):
    return (dst[0] - src[0], dst[1] - src[1])

def length(v):
    return math.hypot(v[0], v[1])

def normalize(v):
    l = length(v)
    if l == 0:
        return (0.0, 0.0)
    return (v[0] / l, v[1] / l)

def collide_circle(a_pos, a_r, b_pos, b_r):
    return length(vec_from_to(a_pos, b_pos)) <= (a_r + b_r)

# --------------------
# Sound loader (optional)
# --------------------
def try_load_sound(path):
    try:
        return pygame.mixer.Sound(path)
    except Exception:
        return None

# --------------------
# Classes
# --------------------
class Player:
    def __init__(self, x, y, image):
        self.pos = [float(x), float(y)]
        self.target = None
        self.speed = PLAYER_SPEED
        self.hp = 150
        self.max_hp = 150
        # image handling
        self.image_original = pygame.transform.smoothscale(image, (72, 72)).convert_alpha()
        self.image = self.image_original
        self.radius = 28
        # Q combo state
        self.q_count = 0
        self.last_q_at = 0

    def update(self, dt):
        # movement
        if self.target:
            dir_vec = vec_from_to(self.pos, self.target)
            dist = length(dir_vec)
            if dist <= 4.0:
                self.target = None
            else:
                dir_n = normalize(dir_vec)
                move_dist = self.speed * dt
                if move_dist >= dist:
                    self.pos[0], self.pos[1] = self.target
                    self.target = None
                else:
                    self.pos[0] += dir_n[0] * move_dist
                    self.pos[1] += dir_n[1] * move_dist
                # rotate toward movement
                angle = math.degrees(math.atan2(-dir_n[1], dir_n[0])) - 90
                self.image = pygame.transform.rotate(self.image_original, angle)

    def draw(self, surf):
        rect = self.image.get_rect(center=(int(self.pos[0]), int(self.pos[1])))
        surf.blit(self.image, rect)
        # HP bar
        bar_w = 100
        bar_h = 8
        x = int(self.pos[0] - bar_w // 2)
        y = int(self.pos[1] - 56)
        pygame.draw.rect(surf, (50,50,50), (x, y, bar_w, bar_h))
        hp_ratio = max(self.hp,0)/self.max_hp
        pygame.draw.rect(surf, (100,220,100), (x+1, y+1, int((bar_w-2)*hp_ratio), bar_h-2))

class Enemy:
    def __init__(self, x, y, image):
        self.pos = [float(x), float(y)]
        self.speed = ENEMY_SPEED
        self.image_original = pygame.transform.smoothscale(image, (68, 68)).convert_alpha()
        self.image = self.image_original
        self.radius = 26
        self.hp = 80
        self.last_shot_at = pygame.time.get_ticks() - random.randint(0, 800)
        self.shoot_interval = random.randint(900, 1600)

    def update(self, dt, player_pos):
        dir_vec = vec_from_to(self.pos, player_pos)
        dir_n = normalize(dir_vec)
        self.pos[0] += dir_n[0] * self.speed * dt
        self.pos[1] += dir_n[1] * self.speed * dt
        angle = math.degrees(math.atan2(-dir_n[1], dir_n[0])) - 90
        self.image = pygame.transform.rotate(self.image_original, angle)

    def try_shoot(self, player_pos, bullets, shuriken_img):
        now = pygame.time.get_ticks()
        if now - self.last_shot_at >= self.shoot_interval:
            dir_vec = vec_from_to(self.pos, player_pos)
            dir_n = normalize(dir_vec)
            vx = dir_n[0] * SHURIKEN_SPEED
            vy = dir_n[1] * SHURIKEN_SPEED
            bullets.append(Shuriken(self.pos[0], self.pos[1], vx, vy, shuriken_img))
            self.last_shot_at = now
            # randomize next shot
            self.shoot_interval = random.randint(800, 1600)

    def draw(self, surf):
        rect = self.image.get_rect(center=(int(self.pos[0]), int(self.pos[1])))
        surf.blit(self.image, rect)

class Shuriken:
    def __init__(self, x, y, vx, vy, image):
        self.pos = [float(x), float(y)]
        self.vx = vx
        self.vy = vy
        self.radius = 8
        self.alive = True
        self.image_original = pygame.transform.smoothscale(image, (36,36)).convert_alpha()
        self.image = self.image_original
        self.angle = 0
        # rotation facing travel direction initially
        dir_n = normalize((vx, vy))
        self.base_angle = math.degrees(math.atan2(-dir_n[1], dir_n[0])) - 90

    def update(self, dt):
        self.pos[0] += self.vx * dt
        self.pos[1] += self.vy * dt
        self.angle += 720 * dt  # spinning
        self.image = pygame.transform.rotate(self.image_original, self.angle + self.base_angle)
        # out of bounds
        if (self.pos[0] < -80 or self.pos[0] > SCREEN_WIDTH + 80 or
            self.pos[1] < -80 or self.pos[1] > SCREEN_HEIGHT + 80):
            self.alive = False

    def draw(self, surf):
        rect = self.image.get_rect(center=(int(self.pos[0]), int(self.pos[1])))
        surf.blit(self.image, rect)

class SwordWave:
    def __init__(self, x, y, dir_n):
        self.pos = [float(x), float(y)]
        self.dir = dir_n
        self.speed = SWORD_WAVE_SPEED
        self.distance_traveled = 0.0
        self.range = SWORD_WAVE_RANGE
        self.radius = SWORD_WAVE_RADIUS
        self.alive = True
        self.angle = math.degrees(math.atan2(-dir_n[1], dir_n[0])) - 90

    def update(self, dt):
        dx = self.dir[0] * self.speed * dt
        dy = self.dir[1] * self.speed * dt
        self.pos[0] += dx
        self.pos[1] += dy
        self.distance_traveled += math.hypot(dx,dy)
        if self.distance_traveled >= self.range:
            self.alive = False

    def draw(self, surf):
        # simple rotated rectangle to look like a blade wave
        surf2 = pygame.Surface((self.radius*4, self.radius*2), pygame.SRCALPHA)
        pygame.draw.ellipse(surf2, (180,220,255,220), (0,0,self.radius*4, self.radius*2))
        surf2 = pygame.transform.rotate(surf2, self.angle)
        rect = surf2.get_rect(center=(int(self.pos[0]), int(self.pos[1])))
        surf.blit(surf2, rect)

class Tornado:
    def __init__(self, x, y, dir_n):
        self.pos = [float(x), float(y)]
        self.dir = dir_n
        self.speed = TORNADO_SPEED
        self.radius = TORNADO_RADIUS
        self.alive = True
        self.duration_ms = TORNADO_DURATION_MS
        self.start_at = pygame.time.get_ticks()
        self.angle = 0

    def update(self, dt):
        self.pos[0] += self.dir[0] * self.speed * dt
        self.pos[1] += self.dir[1] * self.speed * dt
        self.angle += 600 * dt
        if pygame.time.get_ticks() - self.start_at >= self.duration_ms:
            self.alive = False

    def draw(self, surf):
        # draw semi-transparent swirling circle
        surf2 = pygame.Surface((self.radius*2, self.radius*2), pygame.SRCALPHA)
        # swirling gradient-ish circle
        pygame.draw.circle(surf2, (150,200,255,160), (self.radius, self.radius), self.radius)
        pygame.draw.circle(surf2, (200,240,255,80), (self.radius, self.radius), int(self.radius*0.7))
        surf2 = pygame.transform.rotate(surf2, self.angle)
        rect = surf2.get_rect(center=(int(self.pos[0]), int(self.pos[1])))
        surf.blit(surf2, rect)

# --------------------
# Spawning helper
# --------------------
def spawn_enemy_outside(image):
    side = random.choice(["left","right","top","bottom"])
    padding = 20
    if side == "left":
        x = -padding
        y = random.uniform(0, SCREEN_HEIGHT)
    elif side == "right":
        x = SCREEN_WIDTH + padding
        y = random.uniform(0, SCREEN_HEIGHT)
    elif side == "top":
        x = random.uniform(0, SCREEN_WIDTH)
        y = -padding
    else:
        x = random.uniform(0, SCREEN_WIDTH)
        y = SCREEN_HEIGHT + padding
    return Enemy(x, y, image)

# --------------------
# Main game
# --------------------
def main():
    pygame.init()
    pygame.mixer.init()
    screen = pygame.display.set_mode((SCREEN_WIDTH, SCREEN_HEIGHT))
    pygame.display.set_caption("Yasuo — Steel Tempest (Q) vs Infinite Zed")
    clock = pygame.time.Clock()
    font = pygame.font.SysFont(None, FONT_SIZE)

    # Load images
    yasuo_img = pygame.image.load("yasou-.png").convert_alpha()
    zed_img = pygame.image.load("zed-removebg-preview.png").convert_alpha()
    shuriken_img = pygame.image.load("download.jpeg").convert_alpha()

    # Load optional sounds (place these files in same folder if you want sound)
    s_q_sword = try_load_sound("q_sword.wav")
    s_q_tornado = try_load_sound("q_tornado.wav")
    s_enemy_hit = try_load_sound("hit.wav")
    s_player_hit = try_load_sound("player_hit.wav")
    s_spawn = try_load_sound("spawn.wav")

    player = Player(SCREEN_WIDTH//2, SCREEN_HEIGHT//2, yasuo_img)

    enemies = deque()   # use deque for faster pops at both ends
    bullets = []
    sword_waves = []
    tornados = []

    last_spawn = pygame.time.get_ticks()
    score = 0.0
    game_over = False
    paused = False

    # Main loop
    while True:
        dt = clock.tick(FPS) / 1000.0
        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                pygame.quit(); sys.exit()
            elif event.type == pygame.MOUSEBUTTONDOWN and not game_over:
                if event.button == 3:
                    player.target = list(event.pos)
            elif event.type == pygame.KEYDOWN:
                if event.key == pygame.K_ESCAPE:
                    pygame.quit(); sys.exit()
                if event.key == pygame.K_p:
                    paused = not paused
                if event.key == pygame.K_r and game_over:
                    return main()
                if event.key == pygame.K_q and not game_over:
                    now = pygame.time.get_ticks()
                    # reset combo if too slow
                    if now - player.last_q_at > Q_RESET_MS:
                        player.q_count = 0
                    player.q_count += 1
                    player.last_q_at = now

                    if player.q_count < 3:
                        # sword wave
                        # direction: if moving target exists use that, else face mouse pos (last click)
                        if player.target:
                            dir_n = normalize(vec_from_to(player.pos, player.target))
                        else:
                            mx, my = pygame.mouse.get_pos()
                            dir_n = normalize(vec_from_to(player.pos, (mx,my)))
                        sword_waves.append(SwordWave(player.pos[0] + dir_n[0]*36, player.pos[1] + dir_n[1]*36, dir_n))
                        if s_q_sword: s_q_sword.play()
                    else:
                        # tornado
                        if player.target:
                            dir_n = normalize(vec_from_to(player.pos, player.target))
                        else:
                            mx, my = pygame.mouse.get_pos()
                            dir_n = normalize(vec_from_to(player.pos, (mx,my)))
                        tornados.append(Tornado(player.pos[0] + dir_n[0]*36, player.pos[1] + dir_n[1]*36, dir_n))
                        if s_q_tornado: s_q_tornado.play()
                        player.q_count = 0  # reset after tornado

        if not paused and not game_over:
            now = pygame.time.get_ticks()
            # spawn infinite zeds over time (soft cap)
            if now - last_spawn >= SPAWN_INTERVAL_MS and len(enemies) < MAX_ACTIVE_ENEMIES:
                enemies.append(spawn_enemy_outside(zed_img))
                last_spawn = now
                if s_spawn: s_spawn.play()

            # update player
            player.update(dt)

            # update enemies
            for e in list(enemies):
                e.update(dt, player.pos)
                e.try_shoot(player.pos, bullets, shuriken_img)
                if e.hp <= 0:
                    enemies.remove(e)
                    score += 25
                    if s_enemy_hit: s_enemy_hit.play()

            # update bullets
            for b in list(bullets):
                b.update(dt)
                if not b.alive:
                    bullets.remove(b)
                    break
                # bullet hits player
                if collide_circle(b.pos, b.radius, player.pos, player.radius):
                    bullets.remove(b)
                    player.hp -= 18
                    if s_player_hit: s_player_hit.play()
                    if player.hp <= 0:
                        player.hp = 0
                        game_over = True

            # update sword waves
            for w in list(sword_waves):
                w.update(dt)
                if not w.alive:
                    sword_waves.remove(w)
                    continue
                # check collision with enemies
                for e in list(enemies):
                    if collide_circle(w.pos, w.radius, e.pos, e.radius):
                        e.hp -= SWORD_WAVE_DAMAGE
                        try:
                            sword_waves.remove(w)
                        except ValueError:
                            pass
                        break

            # update tornados
            for t in list(tornados):
                t.update(dt)
                if not t.alive:
                    try:
                        tornados.remove(t)
                    except ValueError:
                        pass
                    continue
                # tornado hits multiple enemies: damage + knockback
                for e in list(enemies):
                    if collide_circle(t.pos, t.radius, e.pos, e.radius):
                        e.hp -= TORNADO_DAMAGE
                        # knockback away from tornado center
                        push = normalize(vec_from_to(t.pos, e.pos))
                        e.pos[0] += push[0] * TORNADO_KNOCKBACK
                        e.pos[1] += push[1] * TORNADO_KNOCKBACK

            # enemy touching player contact damage
            for e in list(enemies):
                if collide_circle(e.pos, e.radius, player.pos, player.radius):
                    player.hp -= 22 * dt  # continuous small damage over time
                    if player.hp <= 0:
                        player.hp = 0
                        game_over = True

            score += dt * 4

        # Drawing
        screen.fill((18,18,22))
        pygame.draw.rect(screen, (45,45,55), (18,18, SCREEN_WIDTH-36, SCREEN_HEIGHT-36), 2)

        # entities
        player.draw(screen)
        for e in enemies:
            e.draw(screen)
        for b in bullets:
            b.draw(screen)
        for w in sword_waves:
            w.draw(screen)
        for t in tornados:
            t.draw(screen)

        # HUD
        hp_text = font.render(f"HP: {int(player.hp)}", True, (235,235,235))
        score_text = font.render(f"Score: {int(score)}", True, (235,235,235))
        combo_text = font.render(f"Q Combo: {player.q_count} (press Q) ", True, (190,190,255))
        screen.blit(hp_text, (22, 22))
        screen.blit(score_text, (22, 22 + FONT_SIZE + 6))
        screen.blit(combo_text, (22, SCREEN_HEIGHT - 34))

        info = font.render("Right-click to move • Q to combo (1-2-sword, 3-tornado) • P pause • R restart • Esc quit", True, (150,150,150))
        screen.blit(info, (150, SCREEN_HEIGHT - 34))

        if paused:
            p_surf = font.render("PAUSED", True, (255,220,80))
            screen.blit(p_surf, (SCREEN_WIDTH//2 - p_surf.get_width()//2, SCREEN_HEIGHT//2 - 12))
        if game_over:
            go = pygame.font.SysFont(None, 64).render("GAME OVER", True, (240,80,80))
            sub = font.render("Press R to restart", True, (220,220,220))
            screen.blit(go, (SCREEN_WIDTH//2 - go.get_width()//2, SCREEN_HEIGHT//2 - 48))
            screen.blit(sub, (SCREEN_WIDTH//2 - sub.get_width()//2, SCREEN_HEIGHT//2 + 14))

        pygame.display.flip()

if __name__ == "__main__":
    main()
