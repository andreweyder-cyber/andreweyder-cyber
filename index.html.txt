index.html

import { motion, useInView } from "framer-motion";
import { useRef } from "react";
import { MessageCircle } from "lucide-react";

const CTASection = () => {
  const ref = useRef(null);
  const isInView = useInView(ref, { once: true, margin: "-100px" });

  const handleWhatsApp = () => {
    window.open("https://wa.me/5512991512523?text=Olá! Gostaria de agendar um horário no Lúmen Studio.", "_blank");
  };

  return (
    <section ref={ref} className="py-24 md:py-32 bg-gradient-to-b from-background via-secondary/50 to-secondary relative overflow-hidden">
      {/* Decorative Elements */}
      <div className="absolute inset-0 pointer-events-none">
        <div className="absolute top-1/4 left-1/4 w-64 h-64 rounded-full bg-primary/5 blur-3xl" />
        <div className="absolute bottom-1/4 right-1/4 w-80 h-80 rounded-full bg-accent/5 blur-3xl" />
      </div>

      <div className="container mx-auto px-4 relative z-10">
        <motion.div
          initial={{ opacity: 0, y: 40 }}
          animate={isInView ? { opacity: 1, y: 0 } : {}}
          transition={{ duration: 0.8 }}
          className="max-w-3xl mx-auto text-center"
        >
          {/* Icon */}
          <motion.div
            initial={{ scale: 0 }}
            animate={isInView ? { scale: 1 } : {}}
            transition={{ duration: 0.5, delay: 0.2 }}
            className="w-20 h-20 mx-auto mb-8 rounded-full bg-gradient-rose shadow-gold flex items-center justify-center"
          >
            <MessageCircle className="w-10 h-10 text-primary-foreground" />
          </motion.div>

          {/* Title */}
          <h2 className="font-display text-3xl md:text-4xl lg:text-5xl text-foreground mb-6">
            Agende seu momento de beleza
          </h2>

          {/* Subtitle */}
          <p className="font-body text-lg md:text-xl text-muted-foreground mb-10">
            Reserve um horário no Lúmen Studio e deixe-nos cuidar de você.
          </p>

          {/* CTA Button */}
          <motion.button
            whileHover={{ scale: 1.05 }}
            whileTap={{ scale: 0.95 }}
            onClick={handleWhatsApp}
            className="inline-flex items-center gap-3 px-10 py-5 bg-accent text-accent-foreground font-body font-medium tracking-wider uppercase text-sm rounded-full shadow-gold hover:brightness-110 transition-all duration-300"
          >
            <MessageCircle className="w-5 h-5" />
            Falar no WhatsApp
          </motion.button>
        </motion.div>
      </div>
    </section>
  );
};

export default CTASection;

import { motion } from "framer-motion";
import { Instagram, MessageCircle } from "lucide-react";

const Footer = () => {
  const scrollToSection = (id: string) => {
    document.getElementById(id)?.scrollIntoView({ behavior: "smooth" });
  };

  const currentYear = new Date().getFullYear();

  return (
    <footer className="bg-foreground text-primary-foreground py-16">
      <div className="container mx-auto px-4">
        <div className="max-w-4xl mx-auto">
          {/* Logo & Tagline */}
          <motion.div
            initial={{ opacity: 0, y: 20 }}
            whileInView={{ opacity: 1, y: 0 }}
            viewport={{ once: true }}
            transition={{ duration: 0.6 }}
            className="text-center mb-10"
          >
            <h3 className="font-display text-3xl md:text-4xl mb-3">
              Lúmen <span className="text-gold-light italic">Studio</span>
            </h3>
            <p className="font-body text-primary-foreground/70 text-sm tracking-wide">
              Beleza, técnica e autoestima.
            </p>
          </motion.div>

          {/* Divider */}
          <div className="w-full h-[1px] bg-primary-foreground/20 mb-10" />

          {/* Navigation & Social */}
          <div className="flex flex-col md:flex-row justify-between items-center gap-8">
            {/* Navigation Links */}
            <nav className="flex gap-8">
              <button
                onClick={() => scrollToSection("servicos")}
                className="font-body text-sm text-primary-foreground/70 hover:text-gold-light transition-colors uppercase tracking-wider"
              >
                Serviços
              </button>
              <button
                onClick={() => window.scrollTo({ top: 0, behavior: "smooth" })}
                className="font-body text-sm text-primary-foreground/70 hover:text-gold-light transition-colors uppercase tracking-wider"
              >
                Sobre
              </button>
              <button
                onClick={() => scrollToSection("contato")}
                className="font-body text-sm text-primary-foreground/70 hover:text-gold-light transition-colors uppercase tracking-wider"
              >
                Contato
              </button>
            </nav>

            {/* Social Icons */}
            <div className="flex gap-4">
              <a
                href="https://instagram.com"
                target="_blank"
                rel="noopener noreferrer"
                className="w-10 h-10 rounded-full border border-primary-foreground/30 flex items-center justify-center text-primary-foreground/70 hover:text-gold-light hover:border-gold-light transition-all"
                aria-label="Instagram"
              >
                <Instagram className="w-5 h-5" />
              </a>
              <a
                href="https://wa.me/5512991512523"
                target="_blank"
                rel="noopener noreferrer"
                className="w-10 h-10 rounded-full border border-primary-foreground/30 flex items-center justify-center text-primary-foreground/70 hover:text-gold-light hover:border-gold-light transition-all"
                aria-label="WhatsApp"
              >
                <MessageCircle className="w-5 h-5" />
              </a>
            </div>
          </div>

          {/* Copyright */}
          <div className="text-center mt-10 pt-8 border-t border-primary-foreground/10">
            <p className="font-body text-xs text-primary-foreground/50">
              © {currentYear} Lúmen Studio. Todos os direitos reservados.
            </p>
          </div>
        </div>
      </div>
    </footer>
  );
};

export default Footer;

import { motion, useScroll, useMotionValueEvent } from "framer-motion";
import { useState } from "react";
import { Menu, X } from "lucide-react";

const Navbar = () => {
  const [isScrolled, setIsScrolled] = useState(false);
  const [isMobileMenuOpen, setIsMobileMenuOpen] = useState(false);
  const { scrollY } = useScroll();

  useMotionValueEvent(scrollY, "change", (latest) => {
    setIsScrolled(latest > 50);
  });

  const scrollToSection = (id: string) => {
    setIsMobileMenuOpen(false);
    if (id === "inicio") {
      window.scrollTo({ top: 0, behavior: "smooth" });
    } else {
      document.getElementById(id)?.scrollIntoView({ behavior: "smooth" });
    }
  };

  const navLinks = [
    { label: "Início", id: "inicio" },
    { label: "Serviços", id: "servicos" },
    { label: "Contato", id: "contato" },
  ];

  return (
    <>
      <motion.header
        initial={{ y: -100 }}
        animate={{ y: 0 }}
        transition={{ duration: 0.6 }}
        className={`fixed top-0 left-0 right-0 z-50 transition-all duration-500 ${
          isScrolled
            ? "bg-background/95 backdrop-blur-md shadow-soft py-3"
            : "bg-transparent py-5"
        }`}
      >
        <div className="container mx-auto px-4">
          <div className="flex items-center justify-between">
            {/* Logo */}
            <button
              onClick={() => scrollToSection("inicio")}
              className={`font-display text-2xl transition-colors duration-300 ${
                isScrolled ? "text-foreground" : "text-primary-foreground"
              }`}
            >
              Lúmen <span className="text-gold italic font-medium">Studio</span>
            </button>

            {/* Desktop Navigation */}
            <nav className="hidden md:flex items-center gap-8">
              {navLinks.map((link) => (
                <button
                  key={link.id}
                  onClick={() => scrollToSection(link.id)}
                  className={`font-body text-sm uppercase tracking-wider transition-colors ${
                    isScrolled
                      ? "text-muted-foreground hover:text-primary"
                      : "text-primary-foreground/80 hover:text-primary-foreground"
                  }`}
                >
                  {link.label}
                </button>
              ))}
              <button
                onClick={() => window.open("https://wa.me/5512991512523", "_blank")}
                className={`px-6 py-2 rounded-full font-body text-sm uppercase tracking-wider transition-all ${
                  isScrolled
                    ? "bg-primary text-primary-foreground hover:bg-rose"
                    : "bg-primary-foreground/20 text-primary-foreground hover:bg-primary-foreground/30 backdrop-blur-sm"
                }`}
              >
                Agendar
              </button>
            </nav>

            {/* Mobile Menu Button */}
            <button
              onClick={() => setIsMobileMenuOpen(!isMobileMenuOpen)}
              className={`md:hidden p-2 transition-colors ${
                isScrolled ? "text-foreground" : "text-primary-foreground"
              }`}
              aria-label={isMobileMenuOpen ? "Fechar menu" : "Abrir menu"}
            >
              {isMobileMenuOpen ? <X className="w-6 h-6" /> : <Menu className="w-6 h-6" />}
            </button>
          </div>
        </div>
      </motion.header>

      {/* Mobile Menu Overlay */}
      <motion.div
        initial={false}
        animate={{ opacity: isMobileMenuOpen ? 1 : 0, pointerEvents: isMobileMenuOpen ? "auto" : "none" }}
        transition={{ duration: 0.3 }}
        className="fixed inset-0 z-40 bg-background/98 backdrop-blur-lg md:hidden"
      >
        <div className="flex flex-col items-center justify-center h-full gap-8">
          {navLinks.map((link, index) => (
            <motion.button
              key={link.id}
              initial={{ opacity: 0, y: 20 }}
              animate={{ opacity: isMobileMenuOpen ? 1 : 0, y: isMobileMenuOpen ? 0 : 20 }}
              transition={{ duration: 0.3, delay: index * 0.1 }}
              onClick={() => scrollToSection(link.id)}
              className="font-display text-2xl text-foreground hover:text-primary transition-colors"
            >
              {link.label}
            </motion.button>
          ))}
          <motion.button
            initial={{ opacity: 0, y: 20 }}
            animate={{ opacity: isMobileMenuOpen ? 1 : 0, y: isMobileMenuOpen ? 0 : 20 }}
            transition={{ duration: 0.3, delay: 0.3 }}
            onClick={() => {
              setIsMobileMenuOpen(false);
              window.open("https://wa.me/5512991512523", "_blank");
            }}
            className="px-8 py-3 bg-primary text-primary-foreground rounded-full font-body uppercase tracking-wider text-sm"
          >
            Agendar Horário
          </motion.button>
        </div>
      </motion.div>
    </>
  );
};

export default Navbar;
